[OpenvCloud box](https://youtrack.incubaid.com/issue/0C-46)
----------------

Sellable box with gig branded Mountaintop, OpenvStorage and a management layer in Mothership1, managed by At Your Service.

Git repository:
https://git.aydo.com/0-complexity/openvcloud

## [Trim mountaintop functionality for use in non public cloud environment](https://youtrack.incubaid.com/issue/0C-49)

### [Adapt Billing](https://youtrack.incubaid.com/issue/0C-59)

Even though in this version "Billing" does not make much sense, having an overview of the consumption is still nice. As such, most of the current billing visualization and the payment flows have to be removed.

* Internally, set the price of all items (space, machines, disks) to 0

On the billing page:
* Change "Billing" menu item to "Consumption"
* Remove "Balance & Usage" Block
* Remove paypal payment api
* Remove "History" title
* Remove "Amount, credit and status colums"

![BillingChanges](https://git.aydo.com/uploads/0-complexity/openvcloud/d3fa007c5d/BillingChanges.png)

On the usage report page:
* Remove the costs on accountlevel, spacelevel and machinelevel

![UsageReportChanges](https://git.aydo.com/uploads/0-complexity/openvcloud/24b249d93d/UsageReportChanges.png)

On the Knowledge Base:
* Remove the entire billing section

![BillingKB](https://git.aydo.com/uploads/0-complexity/openvcloud/652bcd6927/BillingKB.png)

On the Quick Tutorial
* Remove the billing explanation on the cloudspace tab

![QuickTutorialBilling](https://git.aydo.com/uploads/0-complexity/openvcloud/d96f09e6ee/QuickTutorialBilling.png)


### [Remove "Or signup" on the login page](https://youtrack.incubaid.com/issue/0C-65)

![SignupAtLoginPage](https://git.aydo.com/uploads/0-complexity/openvcloud/5b80dfed09/SignupAtLoginPage.png)

### [Remove Desktop Deck](https://youtrack.incubaid.com/issue/0C-62)

* Remove from the Home page
* Remove from the Right Menu
![DesktopDeckMain](https://git.aydo.com/uploads/0-complexity/openvcloud/cba9580d06/DesktopDeckMain.png)

* Remove from the Quick Tutorial

![DesktopDeckQuickTutorial](https://git.aydo.com/uploads/0-complexity/openvcloud/ec116410fe/DesktopDeckQuickTutorial.png)

### [Remove Application Deck](https://youtrack.incubaid.com/issue/0C-61)

* Remove application Deck from the Knowledge base

![ApplicationDeckKB](https://git.aydo.com/uploads/0-complexity/openvcloud/710012d540/ApplicationDeckKB.png)

* Remove application Deck from the right menu
* Remove application Deck from the home page

![ApplicationDeckMain](https://git.aydo.com/uploads/0-complexity/openvcloud/ab232323f6/ApplicationDeckMain.png)

* Remove application Deck from the quick tutorial

![QuickTutorialApplicationDeck](https://git.aydo.com/uploads/0-complexity/openvcloud/782fd988be/QuickTutorialApplicationDeck.png)


### [Remove S3](https://youtrack.incubaid.com/issue/0C-58)

No S3 will installed on the OpenvCloud box. As such this functionality needs to be removed both from the UI and from the rest API.
* Remove the Storage rest API
* Remove the link to the Storage API documentation
* Remove the Storage Deck from the menu
* Remove the Storage Deck from Getting Started

![RemoveS3](https://git.aydo.com/uploads/0-complexity/openvcloud/4b09d0a03f/RemoveS3.png)

On the knowledge base:
* Remove the Storage Deck menu item
* Remove the S3 windows client item in technical questions

![RemoveS3KB](https://git.aydo.com/uploads/0-complexity/openvcloud/c56c3e2f46/RemoveS3KB.png)


### [Remove "Sign up" functionality](https://youtrack.incubaid.com/issue/0C-57)

In a private context, no self sign up is desired.

User management can be done through the admin portal, no need for user administration pages in mountaintop UI itself.

Not only the UI for the signup should be removed, this functionality should also be removed from the rest api.

### [Remove public pages (immediately go to login page)](https://youtrack.incubaid.com/issue/0C-56)

### [Remove chat assistance](https://youtrack.incubaid.com/issue/0C-55)

## [GIG branding for mountaintop](https://youtrack.incubaid.com/issue/0C-48)

### [Change page header](https://youtrack.incubaid.com/issue/0C-63)

Remove MS1 logo and dark background, change to http://www.greenitglobe.com style

### [Change "Space with earth" background](https://youtrack.incubaid.com/issue/0C-64)

Replace with Mountaintop background like https://extranet-gig.aydo.com

### [Change page title](https://youtrack.incubaid.com/issue/0C-66)

Change to "OpenvCloud"

![PageTitle](https://git.aydo.com/uploads/0-complexity/openvcloud/5c0cb56cc8/PageTitle.png)

### [Remove the copyright footer](https://youtrack.incubaid.com/issue/0C-67)

![Copyright](https://git.aydo.com/uploads/0-complexity/openvcloud/f3c79e35c4/Copyright.png)

### [Replace MS1 blue](https://youtrack.incubaid.com/issue/0C-72)

Proposition: replace with #345E79;

Search in the CSS for the MS1 blue, and replace it all (Titles, menubar, table headers)

## [Integrate openvstorage with mountaintop](https://youtrack.incubaid.com/issue/0C-47)

Currently the mountaintop software stack uses qcow2 files as volumes for virtual machines.
Instead of these qcow2 files, the openvstorage volumes should be used.

Concept:

* Our current images are converted to openvstorage volumes.
* At vm creation, instead of creating a new qcow file pointing to the master image, a new openvstorage volume is created pointing to the master volume (should be done through the api).
* KVM is started to work with raw files (=the openvstorage volume just created)
* Snapshots are created using the openvstorage api.
* Templates are snapshots on openvstorage of existing volumes

Even though openvstorage does not rely on the volumes being created on the same node as where the hypervisor runs, this does benefit initial performance. This means the current implementation that executes the creation of the volume on the same node as the hypervisor that is going to run the vm should stay in place.

Documentation: http://doc.openvstorage.com

According to Stefaan, the api is probably not sufficient and the python libs can be used:
http://epydocs.openvstorage.com/stable/lib/

### [Procedure for converting qcow images to openvstorage volumes](https://youtrack.incubaid.com/issue/0C-60)

In order to convert our current machine templates, a procedure is needed to convert them to base images on the openvstorage system.

## [Install an OpenvCloud environment through At Your Service](https://youtrack.incubaid.com/issue/0C-50)

### [Install management in Mothership1](https://youtrack.incubaid.com/issue/0C-51)

Open questions:

* DNS
* Replication
* SSL certificate: custom or wildcard

### [Install OpenvStorage on box nodes](https://youtrack.incubaid.com/issue/0C-52)

### [Install cpunode service on box nodes](https://youtrack.incubaid.com/issue/0C-53)

### [Setup openVPN from the cloudbox to the management on MS1](https://youtrack.incubaid.com/issue/0C-68)

## General tasks

### [Fork Mountaintop codebase](https://youtrack.incubaid.com/issue/0C-69)

Fork the current MS1 implementation to https://git.aydo.com/0-complexity/openvcloud
