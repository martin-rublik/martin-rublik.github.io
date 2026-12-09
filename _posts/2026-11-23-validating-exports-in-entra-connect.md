---
layout: post
title: "validating Entra Connect changes before they reach production"
date: 2026-12-08 19:00:00 +0100
tags: entra-id entra-id-governance entra-connect
toc: include
---

## Notes & motivation
Entra Connect and Microsoft Identity Manager (MIM) are robust, state-based identity
synchronization engines that enable you to safely connect systems and their
identity stores.

They allow you to perform bulk transformations of object attributes and automate
identity provisioning at scale. This is a powerful but double-edged capability.
On one hand, it enables you to quickly provision identities and implement
attribute mappings in target systems (for Entra Connect, this typically means
Entra ID and connected services). On the other hand, it also makes it easy to
introduce large-scale configuration errors if changes are not carefully designed
and validated.

One of the key strengths of Entra Connect and MIM is their ability to stage
synchronization changes locally before exporting them to target systems. This
allows you to review and validate the planned exports before committing any
changes.

Unfortunately, you don't get the same capabilities with [Entra Cloud
Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync).
The capabilities I miss most are swing migration, attribute-based filtering, and
synchronization previews.

While you can test provisioning rules with Entra Cloud Sync, testing rules and
previewing changes before committing them are two different approaches. In my
view, they should complement each other rather than be mutually exclusive. This
is why I miss the ability to review and commit pending exports in Entra Cloud
Sync.

In fact, I still believe that Entra Connect remains a better fit for complex
enterprise environments than Entra Cloud Sync, but that's a discussion for
another post.

## Typical change process for more complicated Entra Connect updates

My typical workflow for implementing new changes in Entra Connect rules looks like this:

<div class="mermaid">
flowchart TD
    classDef highlighted stroke-width:4p, stroke:red
    subgraph DEV[DEV]
        direction TD
        A[prepare config]
        B[test]
        A --> B
        B --> A
    end

    subgraph PREPROD[PREPROD]
        direction TD
        C[deploy]
        D[test]
        C-->D        
    end

    subgraph PROD[PROD]
        direction TD
        subgraph P[Preparation]
            direction LR
            J[compare config between Entra Connect servers and compare pending exports]
            E[deploy on staging Entra Connect]
            F["`**perform checks on staging Entra Connect**`"]
            
            J-->E
            E-->F
            class F highlighted
        end
        subgraph R[Rollout]
            G[perform swing migration]
            H[deploy config on the remaining Entra Connect servers]
            I[compare configs between Entra Connect servers]
            G-->H
            H-->I
        end
        P ---> R        
    end

    DEV-->PREPROD
    PREPROD-->PROD
</div>

I’ll elaborate on the **'Performing the checks'** step, highlighted in the
diagram, later in this post. First, however, I'd like to describe the overall
process.

I start by developing and testing the rules in a dedicated development
environment. There, I can stop and restart synchronization at any time, perform
various tests, and make ad hoc changes as needed.

Once the development phase is complete, I prepare the rule changes for
deployment using PowerShell. This allows me to deploy the same changes
consistently to PREPROD and PROD while keeping rule GUIDs and precedence
properly aligned. It also makes it easier to track configuration changes through
source control or, at the very least, configuration backups.

In PREPROD, testing focuses less on functionality and more on validating
attribute flows and assessing the overall impact of the changes. If any issues
are identified, I return to the DEV environment, make the necessary adjustments,
retest, and repeat the process.

Finally, in PROD, I deploy the changes to the staging server first. There, I can
review the pending exports and validate them before performing the [swing
migration](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version#swing-migration).
If I discover any discrepancies or significant inconsistencies, I can still
revert the changes without affecting the production environment.

## Performing checks on staging Entra Connect
When changing synchronization rules, I typically perform two types of checks:

* Verify that the attributes and object types affected by the change behave as
  expected. In other words, the changes are applied only to the intended objects
  and attributes.
* Verify that attributes and object types outside the scope of the change remain
  unaffected.

I start by testing the changes on a small set of objects (canaries) and then
move on to validating their impact at scale.

I use the synchronization preview feature for the first type of test and the
pending exports view for the second. The former helps validate the expected
behavior of individual objects, while the latter helps assess the broader impact
across the environment before any changes are committed.

### Using synchronization preview
It makes sense to control the synchronization cycle manually while performing
synchronization preview checks. 

To do this, you need to disable the scheduler.

> ❗️BEWARE:❗
> Don't forget to re-enable the scheduler after you are done with the checks.

{% include code-button.html %}
```powershell
# disable synchronization sync cycle
Set-AdSyncScheduler -SyncCycleEnabled $false
# verify that the scheduler is disabled
Get-ADSyncScheduler | Select-Object SyncCycleEnabled
```

Next you can either perform delta / full import (depending on where the change
is originating) or search through connector space and perform (full / delta) synchronization
preview.

The import is necessary in case you are adding large number of objects, or
adding a new attribute in the synchronization. The full sync generally makes
sense when changing rules or attribute mappings.

To run import just right click the respective connector and choose `Run...`.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/run-connector-import.png" %}

Next you can choose what do you wish to run, choose your prefered import cycle.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/run-connector-import2.png" %}

After the import is complete, newly added or modified objects will appear in the
synchronization statistics.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/object-sync-preview.png" %}

You can either select an object from there or search for your canary objects in
the connector space using their distinguished name (DN).

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/canary-preview.png" %}

I generally recommend the second approach. Choose several objects that should be
affected by the change, along with several that should remain unaffected. It's
also worth selecting a few additional objects at random as a sanity check.

Once you've identified the objects, perform a synchronization preview for each
of them and review the results.

The results differ based on the object and attribute modification type (OMODT/AMODT).

OMODT - **O**bject **MOD**ification **T**ype - indicates the operation performed on an object:
* **Add** - Create a new object.
* **Update** - Modify an existing object.
* **Delete** - Delete an existing object.

AMODT - **A**ttribute **MOD**ification **T**ype - is describing changes at the individual attribute level. For example,
`OMODT = Update` with `AMODT = Add` means an attribute value is being added to an
existing object.

I'll use a few screenshots to illustrate the process and highlight some
practical tips along the way. After all, a picture is worth a thousand words.

First, choose whether you want to perform a delta or full synchronization
preview.

In general, a delta synchronization preview is sufficient to verify changes to
attributes that were imported during the most recent delta synchronization
cycle.

If you have recently modified synchronization rules, however, you should perform
a full synchronization preview unless you are certain that all affected
**objects and attributes** have also changed since the last synchronization
cycle.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/generate-preview.png" %}

The Entra Connect synchronization engine will now generate a preview. If the
object is processed and projected into the metaverse, you'll be able to review
the subsequent synchronization steps.

On the other hand, if the object is filtered out during import, which is
generally highly uncommon, you'll see a result similar to the following.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/filtered-object.png" %}

For objects that are projected to the metaverse, you'll see something similar to the following.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/metaverse-projection.png" %}

You can see how values flow into the metaverse, which synchronization rules are
applied, and how individual attributes are transformed. The preview also shows
the attribute values before and after synchronization, making it easier to
verify that the changes behave as expected.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/metaverse-rules.png" %}

Finally, you can review the connector attributes that will be updated as a result of the synchronization.

I highly recommend sorting the list by **Final Value**. In fact, it's worth
sorting twice, as multi-valued attributes are typically listed after entries
marked as **(Unchanged)**. This makes it easier to spot modifications and review
the final state of the affected attributes.

Depending on your expectations you should check the Entra ID connectors or
on-premises connectors for changes and you can see what changed and what is
about to be exported.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/pending-export.png" %}

### Analysing pending exports

So far, we have validated the expected changes using a small set of canary
objects. Now it's time to assess the impact at scale.

Be aware that this phase requires running either a delta or full synchronization
cycle. Depending on the nature of the changes, reverting them may be difficult
without a database backup, connector space cleanup, or an initial
synchronization.

That said, it is still far preferable to identify issues at this stage than to
discover them later as part of a production incident.

After running a synchronization cycle, you can review the pending export
changes. For this purpose, you can use the `csexport.exe` utility included with
Entra Connect.

To export pending changes you can use following command. 
> ❗BEWARE:❗
>
> Depending on the number of pending exports, the generated file can become
> quite large.
>
> It is recommended to store the file on a non-system drive and preferably on a
> disk that is not used for the Entra Connect database. Exporting the data can
> also take a significant amount of time, especially in larger environments.

{% include code-button.html %}
```powershell
 & 'C:\Program Files\Microsoft Azure AD Sync\Bin\csexport.exe' `
    "connector.name" `
    /f:x `
    F:\TEMP\20261204-connector.name-pending-changes.xml
```

for example for Entra ID connector `contoso.com`: 

{% include code-button.html %}
```powershell
 & 'C:\Program Files\Microsoft Azure AD Sync\Bin\csexport.exe' `
    "contoso.onmicrosoft.com - AAD" `
    /f:x `
    F:\TEMP\20261204-contoso.AAD-pending-changes.xml
```

Once the export is finished you can review it using native
`csexportanalyzer.exe` utility or [CSExporter reporting
tool](https://github.com/FIMTooler/csReporter).

I like the former, and I've included limited support for multivalue properties
through powershell.

Following command will produce a CSV report for single value attributes along
with object IDs and OMODT and AMODT values.

We are skipping, last two lines as those typically contain summary information
which breaks CSV file structure.  

{% include code-button.html %}
```powershell
 & 'C:\Program Files\Microsoft Azure AD Sync\Bin\CSExportAnalyzer.exe' `
    F:\TEMP\20261204-contoso.AAD-pending-changes.xml | `
    Select-Object -SkipLast 2 |
    Set-Content 'F:\TEMP\20261204-contoso.AAD-pending-changes.csv' -Encoding UTF8
```

Once you see the CSV you can either manipulate / check it in excel or analyze in
PowerShell further.

I recommend checking at least number of operations and affected attributes. That
is quite easy, either via Excel and pivot table or via PowerShell. Since I'm not
a friend of Excel I use a PS trick to group by two attributes.

```powershell
Import-Csv 'F:\TEMP\20261204-contoso.AAD-pending-changes.csv' | `
    Group-Object -Property AttrName,AMODT | select count,name |  sort -Property Count -Descending
```

This will output something similiar to following picture.

{% include gimage.html uri="/assets/pictures/202611-entra-connect-validation/entra-pending-exports-at-scale.png" %}

Here, you can see a large number of `employeeId` updates, followed by a smaller
number of routine changes that would be expected during normal operations. Of
course, it's still up to you to review and verify the pending exports 🤓.

It is also worth keeping the CSExport dump as a backup. Besides providing a
convenient snapshot of the pending changes, it preserves the original values as
well, including those of multi-valued attributes.

To extract the multi-value attributes you will need the original XML. I prepared
a script for extracting those as well but that would be for another blog-post.

## Epilogue

And bonus question, do you know what have we forgotten? Enabling Entra Connect
Sync scheduler.

Of course only if you are OK with the pending exports ...

To enable that please run:

{% include code-button.html %}
```powershell
Set-ADSyncScheduler -SyncCycleEnabled $true
Get-ADSyncScheduler | Select-Object SyncCycleEnabled
```