# CMS Selection

## What VTA needs in a CMS:

### Must have/be:
* Open Source platform (must be [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software), preferably on GitHub)
* The CMS project must be recent and updated regularly by the maintainers
* Mobile-friendly - very easy to use and navigate on mobile devices, for both content owners/creators and end users.
* I18n translation support - VTA is required by law to translate critical information in different languages so that everyone using the system can understand how to use it.
* Native site search (preferably using something like [Solr](http://lucene.apache.org/solr/), [Lucene](https://lucene.apache.org/), and [ElasticSearch](https://www.elastic.co/)
* Standardized templates that limit what content editors/creators can change per Web Content Style Guide
* Easy drag-and-drop style editing for content creators. Most people at VTA who maintain the website are not programmers, so they need to be able to log into the administration area and create pages and update content without having to touch any code.
* Ability to customize and create custom elements (slideshows, tabbed containers, social media, dynamic/javascript widgets) 
* Easily add/edit/remove UI elements according to Web Content Style Guide
     * Yes, UMBRACO allows for extensive add/edit/removal of UI elements by various users
* deployable to both cloud and on-prem
* User roles (Administrator, editor, writer, translator…)
    * Yes, UMBRACO supports multiple roles
* Content approval workflows (to allow editors to approve or reject new content that’s being added by writers)
    * Yes (https://our.umbraco.org/projects/backoffice-extensions/workflow/)
* "Auditing" workflow that reminds content owners to review/update content on a set frequency and submit for approval
    * Unsure if possible in UMBRACO (https://our.umbraco.org/forum/developers/extending-umbraco/13426-Creating-a-multi-step-content-approval-workflow)
* Public preview for content editors to share
    * Yes (https://umbraco.com/features-for-content-editors-and-authors/preview-of-site-before-publishing/)
* Upload/edit/caption images without leaving page edit window
    * Yes this is possible in UMBRACO
* Easy to add GovDelivery "subscribe" box tied to matching topic code
    * Unsure if possible in UMBRACO

### Nice to have/be:
* Good langage (Java, NodeJS, Python, or C#, not PHP)
* [containerized](https://www.docker.com/) and deployable using [Kubernetes](http://kubernetes.io/)


### Why [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)?

* Platform longevity: even if the company or group of people who support the CMS abandon the project, VTA or others can continue to maintain and use the code.
* Transparency: The code base can be inspected to ensure that the code does what we want and nothing nefarious.
* Cost: While "free" and open source software might be free to use by anyone, that doesn’t always mean it costs nothing. There are costs associated with maintaining and getting the project running, but these costs are usually less than paying for a proprietary platform on top of hosting and customization costs.

### Problems with current SalesForce CMS website:

* Closed-source
* Very pricy
* Unintuitive editing
* Templates in use right now do work with mobile, but could be much better
* Custom widgets not possible without having to contact the work out
* Translation support is obfuscated/unclear and not being utilized currently. Right now, the website uses Google Translate.
* Only deployable through SalesForce
* Content structure very confusing and sprawling for first-time users
* Search is with Google Search (no native site search)


## How does Umbraco meet the VTA requirements?

* open source code base
* Built on C# and asp.net, which a good language and is also open source
* Translation support with a "translator" role
* Ability to create custom templates using the powerful [razor syntax](https://www.asp.net/web-pages/overview/getting-started/introducing-razor-syntax-c)
* Ability to create custom elements
* Rich user and role support
* Drag-and-drop content editing, including custom elements
* Deployable to on-prem with MsSQL or using Azure

## Design

### Other transit agency websites

* [samTrans](http://www.samtrans.com/)