I wrote this content for the Windows 95/98/NT SDK, which shipped as part of the Microsoft Developer Network. I was the writer for a set of technologies designed to reduce the total cost of ownership (TCO) of Windows, which was a concern for system administrators at the time. It was very expensive to have IT specialists log in to every Windows Server instance to manually update the operating system. 

The solution to this was Windows Installer, a technology still in use today. Windows Installer is a service that runs in Windows that parses installer files containing metadata about the installation along with the actual software to be installed, then executes the instructions to add the software to Windows.

<BODY BGCOLOR = #FFFFFF TEXT = #000000>

<h1><a name="_msi_legal_information"></a>Legal Information</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<h1>Windows Installer Programmer's Reference</h1>
<p>
This is a preliminary document and may be changed substantially prior to final commercial release. This document is provided for informational purposes only and Microsoft makes no warranties, either express or implied, in this document. Information in this document is subject to change without notice. The entire risk of the use or the results of the use of this document remains with the user. The names of companies, products, people, characters, and/or data mentioned herein are fictitious and are in no way intended to represent any real individual, company, product, or event, unless otherwise noted. Complying with all applicable copyright laws is the responsibility of the user. No part of this document may be reproduced or transmitted in any form or by any means, electronic or mechanical, for any purpose, without the express written permission of Microsoft Corporation. </p>
<p>
Portions of this document specify and accompany software that is still in development. Some of the information in this documentation may be inaccurate or may not be an accurate representation of the functionality of final documentation or software. Microsoft assumes no responsibility for any damages that might occur directly or indirectly from these inaccuracies.</p>
<p>
Microsoft may have patents, patent applications, trademarks, copyrights, or other intellectual property rights covering subject matter in this document.  Except as expressly provided in any written license agreement from Microsoft, the furnishing of this document does not give you any license to these patents, trademarks, copyrights, or other intellectual property.</p>
<p>
  1985-1998 Microsoft Corporation. All rights reserved.</p>
<p>
ActiveX, BackOffice, DirectX, JScript, Microsoft, Microsoft Press, MS, MS-DOS, MSDN, Visual Basic, Visual C++, Windows, Win32, Win32s, and Windows NT are either registered trademarks or trademarks of Microsoft Corporation in the United States and/or other countries. OS/2 is a registered trademark licensed to Microsoft Corporation.</p>
<p>
Other product and company names mentioned herein may be the trademarks of their respective owners.</p>
<p>&nbsp;</p>

<h1><a name="_msi_roadmap_to_installer_technology_documentation"></a>Roadmap to Windows Installer Documentation</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Microsoft<font face="Symbol"> </font> Windows  installer documentation contains general sections that provide useful information to all developers as well as sections that apply to particular tasks and audiences. To help you find the information you need, the following list describes each section of the installer documentation:
<ul>
<li>
<a href="over_2fjm.htm">About Windows Installer</a> contains high-level information useful to all developers. </li>
<li>
<a href="over_6qb6.htm">Using Windows Installer</a> contains a sample application and procedures that use the installer service functions. </li>
<li>
<a href="msi_8vqd.htm">Installer Function Reference</a> contains reference material for the installer service functions. These functions access an installer package to install and manage an application. </li>
<li>
<a href="novr_0q0e.htm">Installer Package Programmer's Reference</a> contains overview and reference material for developers who create or modify an installer package. This section is primarily for developers writing tools to create packages for application developers using the new installer. The information is also useful for application developers and administrators who want to modify the installer package and installation process through custom actions.</li>
</ul>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_about_windows_installer"></a>About Windows Installer</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
To install your applications efficiently and reduce the total cost of ownership (TCO) for your customers, you can use the Microsoft  Windows  installer. The topics in this section cover the major areas of functionality of the installer, such as:
<ul>
<li>
<a href="over_4p7y.htm">Just-In-Time installation</a></li>
<li>
<a href="over_4ucz.htm">Advertising applications and features</a></li>
<li>
<a href="over_8p83.htm">Components and features</a></li>
<li>
<a href="over_2ysz.htm">Merges and transforms</a></li>
<li>
<a href="over_9jjh.htm">Installation mechanism</a></li>
</ul>
<p>
For procedures and a sample application that use installer functions, see <a href="over_6qb6.htm">Using Windows Installer</a>. </p>
<p>&nbsp;</p>

<h1><a name="_msi_just_in_time_installation"></a>Just-In-Time Installation</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
With traditional installation technology, it was necessary to exit an application and rerun setup to perform an installation task. This commonly occurred whenever a user wanted a feature or product they had not chosen during the first run of setup. This often made the process of product configuration inefficient because it required the user to anticipate which functionality they required <i>before</i> they ever used the product.</p>
<p>
Just-in-time installation makes it possible to offer functionality to users and applications in the absence of the files themselves. This notion is known as <a href="dglo_2yyh.htm#_msi_advertise_gly">advertising</a>. The Microsoft  Windows  installer has the capability of advertising functionality and to make just-in-time installations of application features or entire products. Whenever a user or application activates an advertised feature or product the installer proceeds with an installation of the needed components. This speeds up and shortens the configuration process because additional functionality can be accessed without having to exit and rerun another setup procedure. </p>
<p>
When a product uses the installer, a user can choose at setup time which features or applications to install and which to advertise. Then if while running an application the user requests an advertised feature that has not yet been installed, the application will call the installer to enact a just-in-time <a href="over_7226.htm">feature level installation</a> of the necessary files. If the user activates an advertised product that has not yet been installed, the operating system will call the installer to enact a just-in-time <a href="over_1e7i.htm">product level installation</a>.</p>
<p>
For more information about how the installer enacts product and feature level installations see the section <a href="over_4ucz.htm">Advertising Applications and Features</a>.</p>
<p>
Advertisement and just-in-time installation can also facilitate <a href="over_0d84.htm">system management</a> by enabling administrators to designate applications as required or optional for different groups of users. There are two types of advertising known as 'assigning' and 'publishing.' If an administrator assigns an application to a group, then these users can install the application on demand. If however the administrator publishes the application to the group, no entry points will appear to these users and a just-in-time installation will only be activated if another application activates the published application.</p>
<p>
For more information about the two types of advertising see the section <a href="over_5lgn.htm">Assigning and Publishing</a>.</p>
<p>
For information on starting an application for the first time, see <a href="over_392m.htm">Initializing An Application</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_advertising_applications_and_features"></a>Advertising Applications and Features</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Microsoft  Windows  installer supports advertising of applications and features. Advertising is a mechanism whereby an application that is not installed can however be accessed as though it were installed. Only the registry entries and other necessary information are placed on the local computer. When a user activates an advertised application the installer automatically installs the necessary components as described in <a href="over_4p7y.htm">Just-In-Time Installation</a>. </p>
<p>
The installer can access an advertised feature of an installed product without the support of the user's operating system by enacting a <a href="over_7226.htm">feature level installation</a>. The installer however does require the support of the operating system to access an advertised product that has not yet been installed, and in this case the installer must enact a <a href="over_1e7i.htm">product level installation</a>.</p>
<p>
There are two types of advertising known as 'assigning' and 'publishing.' Assigning an application populates the user interface and the application appears essentially installed to the user. Publishing, by contrast, does not populate the user interface. Another application on the user's machine however can activate the published application. The distinction between assigning and publishing is a central part of the installer's capability to enhance <a href="over_0d84.htm">system management</a>. For more information about the two types of advertising see the section <a href="over_5lgn.htm">Assigning and Publishing</a>.</p>
<p>&nbsp;</p>

<h2><a name="_msi_feature_level_installation"></a>Feature Level Installation</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/over3.gif" border=0></p>
<p>
The figure above illustrates a feature level install that is enacted when a user requests the advertised functionality of an installed application. Because the application is installed it can call the installer's API on the user's behalf and have the requested feature installed. The installer then queries the system to return the current state of the feature. Finally, the installer installs of any missing components required by the feature and returns a path to the components back to the application. </p>
<p>&nbsp;</p>

<h2><a name="_msi_product_level_installation"></a>Product Level Installation</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/over4.gif" border=0></p>
<p>
The figure above illustrates the interaction between the operating system, the installer service, and an uninstalled advertised product during a product level installation. Because an uninstalled product cannot call the installer itself, the installation of the product requires that the operating system employ the installer's API. It is therefore possible to advertise an entire product when using the installer with Windows NT 5.0 because both OLE and the Shell make use of the installer's API. As illustrated in the figure, when a user activates the advertised product from an entry point the operating system calls the installer to install the product. After the installation is completed the installer returns a path to the now installed product back to the operating system which then launches the application.</p>
<p>
Product level installation is a central part of the installer's capability of supporting <a href="over_0d84.htm">system management</a> by using <a href="over_5lgn.htm">assigning and publishing</a>.</p>
<p>&nbsp;</p>

<h2><a name="_msi_assigning_and_publishing"></a>Assigning and Publishing</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The two types of advertising are assigning and publishing. An application appears installed to a user when that application is assigned to the user. That is, the <b>Start</b> menu contains the appropriate shortcuts, icons are present, files are associated with the application, and registry entries reflect the application's installation. When the user tries to open an assigned application, it is installed as described in <a href="over_4p7y.htm">Just-In-Time Installation</a>.</p>
<p>
Publishing, by contrast, does not populate the user interface. However, if another application attempts to open the published application there is enough information present to install the application. A published application can also be opened through its file association or Multipurpose Internet Mail Extension (MIME) type. A user could also start the installation on demand by using a list of published applications that has been authored into the installer package.</p>
<p>
Assigning and publishing enables an administrator to make applications required or optional to different groups of users. Published applications do not overwrite file associations of assigned applications, so optional applications do not interfere with required applications. This is a central part of how the installer can be used to improve <a href="over_0d84.htm">system management</a>.</p>
<p>&nbsp;</p>

<h2><a name="_msi_system_management"></a>System Management</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
A number of system management benefits result from applications using the installer. </p>
<p>
An administrator can use the installer to tailor an installation to the user's specific needs. Only those features that are useful for a group of users need to be available in the user interface. These features can be upgraded by the administrator without the user's intervention or knowledge.</p>
<p>
The management API enables the installer to manage all file paths on behalf of a product or application. An application using the installer can ask the service for a path to a given component at runtime. This frees applications from dependency on static file paths which often change between machines and can sometimes point to missing files.</p>
<p>
An application using the installer can populate its user interface with features that are run locally or from the source with little or no visible difference to the user. An application runs identically regardless of the actual installation state because the installer resolves component file locations by querying the installation database. It can in some cases be more efficient to run a feature from the source instead of locally. </p>
<p>
The installer can remove unused features from the local hard drive, as well as install features on demand, because the installer increments a usage count when applications request features. Applications therefore can keep track of usage statistics and request that the installer remove components that are not being used. Because the installer database is system-wide, the installer can keep usage counts of a feature for all client applications.</p>
<p>&nbsp;</p>

<h1><a name="_msi_components_and_features"></a>Components and Features</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
A Microsoft  Windows  installer application consists of features and components. A feature is a building-block of an application from the user's perspective. A component is a building-block of an application from the programmer's perspective. You can use this system of separating applications into components and features to make installation and system management transparent to the user.</p>
<p>
A feature is a specific capability of an application as seen from the user's perspective. For example, a feature could be a spell-checker, thesaurus or  a group of clip-art. Users want to know what they can do with a program; they are not concerned about the constraints under which you build the application. In other words, users do not care how you actually separate the program into pieces. You can structure features into a hierarchy so that when a child feature is installed, the parent feature is installed as well.</p>
<p>
A component, in contrast, is how you break down an application. Examples of  components are a group of related files, a COM object, or a library.</p>
<p>
When a user selects clip-art files from a feature list, the associated component is installed. The component could be a viewer and a indexer for the clip-art.</p>
<p>
Deciding how to separate an application into components involves a trade-off between performance and resiliency. Each component has a KeyPath  associated with it. This KeyPath can be a file, registry key, or blank which indicates a directory. When a component is used, the installer checks the existence of the KeyPath. If the KeyPath is in its proper location, the installer assumes that the entire component is installed correctly. Thus if you use many small components, the installer checks the validity of the installation thoroughly, but checking many files can slow your application.</p>
<p>
The relationship between features and components also defines the pieces in which an application is installed. From the user's perspective applications are installed one feature at a time; however, the installer resolves these features into components to actually carry out the installation. In other words, applications are installed component-by-component from the operating system's perspective, and installed feature-by-feature from a user's perspective.</p>
<p>
While a many-to-many relationship between features and components is possible, the mechanism is most efficient when the relationship is as one-to-one as possible. It is possible for a component to map to more than one feature, but all parts of the component should do this together. Components are associated with a single folder. All files that are part of a component must reside in the same folder. Also, all parts of a component, whether they are registry entries or files are installed together. Thus, if your proposed component has portions with different setup logic, you must break the component into smaller pieces.</p>
<p>
A feature can use the facilities of one or more components just as a component can be used by more than one feature. In addition, features can have their own hierarchical structure. This makes it easier to install groups of related features together.</p>
<p>
For more information on using features, see the <a href="over_8oj0.htm">Feature Request Model</a> and <a href="over_2qcl.htm">Requesting a Feature</a>. For more information on separating an application into features and components, see <a href="over_69ir.htm">Separating an Application into Features</a> and <a href="over_88hf.htm">Separating an Application into Components</a>.</p>
<p>&nbsp;</p>

<h2><a name="_msi_separating_an_application_into_features"></a>Separating an Application into Features</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
One of the most important aspects of making an application work effectively with the new installer is separating the application into features and components. For information on separating an application into components, see <a href="over_88hf.htm">Separating an Application into Components</a>. For more information on features, see <a href="over_8p83.htm">Components and Features</a>.</p>
<p>
If you answer no to one or more of the following questions, you might want to reconsider identifying that aspect of your application a feature:
<ul>
<li>
Does the feature present a single functionality to the user?</li>
<li>
Does it make sense to install the feature by itself?</li>
<li>
Conversely, does it make sense to install the entire feature at once?</li>
<li>
Might an administrator want to make the feature available or unavailable depending on the needs of groups of users?</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_separating_an_application_into_components"></a>Separating an Application into Components</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
One of the most important aspects of making an application work effectively with the installer is separating the application into features and components. For information on separating an application into features, see <a href="over_69ir.htm">Separating an Application into Features</a>. For more information on components, see <a href="over_8p83.htm">Components and Features</a>.</p>
<p>
If you answer no to any of these questions, you should consider separating the application into components differently:
<ul>
<li>
Do your application's features and components have a close relationship? </li>
<li>
Do all parts of the component map to a common feature? </li>
<li>
Do all files of a component have a common installation location? </li>
<li>
Do all parts of the component have a common setup logic?</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_feature_request_model"></a>Feature Request Model</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
As you write applications for the installer environment, remember that the file locations and installation state of features are flexible. Because a particular installation can access the files from a variety of locations, the application benefits most from the flexibility the installer provides if the application always requests features from the installer. Requesting features from the installer provides the added advantage of accurately maintained usage metrics. For a procedure that shows how to request a feature, see <a href="over_2qcl.htm">Requesting a Feature</a>.</p>
<p>
If the application calls <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a> before the application accesses a feature, the installer maintains usage metrics. One way an application might use this information is to remove a rarely used feature from the hard drive or to move a frequently used feature from the source medium to the local hard drive.</p>
<p>
To request features in the installer, use <a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a>, <a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a>, <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a>, <a href="msi_7gh1.htm"><b>MsiGetFeatureUsage</b></a>, <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a>, and <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a> as shown in the following diagram.</p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/over2.gif" border=0></p>
<p>
</p>
<p>&nbsp;</p>

<h2><a name="_msi_component_management"></a>Component Management</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
As well as being an installation technology, the installer manages the complex array of components found in applications. The installer saves system state to track everything needed for an application to install and run smoothly. It can resolve which applications require a particular component, which files make up that component, and where those files are. The installer can also determine when a file is no longer needed and can safely remove it, reducing wasted disk space.</p>
<p>
There is also an installation database that describes how to install an application in any situation. This database includes tables for registry entries, directory structure, components, features, files, installation sequence, dialog boxes, and controls. For example, if an application requests a particular feature (for more information, see <a href="over_2qcl.htm">Requesting a Feature</a>), and the application requests the installer to install the feature, the installer runs a query that resolves issues such as:
<ul>
<li>
Which components belong to that feature</li>
<li>
Which files belong to the components</li>
<li>
Which registry entries need to be changed</li>
<li>
Which actions need to be performed</li>
</ul>
<p>
This process is shown in the following illustration. </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/over1.gif" border=0></p>
<p>
The installer also enables the application to keep usage metrics on components. So, when a component is not being used, it can be taken off the hard drive, further reducing the disk space requirements. For a stand-alone user, this method can eliminate the usual installation process; this user can simply start using a new application. As features are used, components are migrated off the installation medium and onto the hard drive. After a time, the optimal configuration for that user is locally available. Only the components used regularly take up any disk space. Because installations can become much more efficient, developers are free to incorporate more features without the risk of complicating the setup procedure, or taking up too much disk space.</p>
<p>&nbsp;</p>

<h2><a name="_msi_resiliency"></a>Resiliency</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Another benefit of installer <a href="over_5sl0.htm">component management</a> capabilities is the added resiliency available to applications. </p>
<p>
Because applications have become more complex, they can be prone to difficulties. For example, components can be deleted by a user or even another application, files can become corrupt, components can be replaced with incompatible versions. The installer provides applications the capability to recover gracefully from such situations without presenting the user with error messages. If the installer is unsuccessful at providing a component, the application can respond in the following ways:
<ul>
<li>
Attempt to repair the file if it has become corrupted. </li>
<li>
Reinstall the feature according to one of a number of possible criteria. For example, you can choose to reinstall a feature only if the current version is older than the version available on the source or only if the current file is corrupt in some manner. For information on installing, see <a href="over_37e6.htm">Installing an Application</a>. For information on reinstalling, see <a href="over_3fse.htm">Reinstalling a Feature or Application</a>.</li>
<li>
Reinstall aspects of an application, such as shortcuts and registry entries.</li>
</ul>
<p>
Another way that applications can fail is that the resources the applications require are unavailable. Applications that rely on network resources for <a href="over_4p7y.htm">just-in-time installation</a> are especially susceptible to such failures. However, the installer has also implemented a resiliency feature known as the source list. The source list contains the locations that the installer searches for installation packages. The entries in this list can be network locations, Uniform Resource Locators (URLs), or compact discs. If one of these sources fails, the installer can quickly and seamlessly try the next. </p>
<p>
If an application utilizes these resiliency methods, a great number of recovery methods must fail before the user is presented with an error message.</p>
<p>&nbsp;</p>

<h1><a name="_msi_merges_and_transforms"></a>Merges and Transforms</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Because Microsoft  Windows  installer uses a relational database, you can manipulate the installation process by applying transform and merge operations to the installation database. A transform makes changes to some of the elements of a single database, for example, a transform can be used to change the language in the user interface of an application. A merge combines two databases into a single database. This means that the installation database for a component of the application can be developed separately and then later merged into the main installation database. By using multiple transforms and merges together, the user gains much more control over the installation process with the installer than is possible with other installation technologies.</p>
<p>
Primary uses for transforms include:
<ul>
<li>
Customizing packages for particular groups of users<p>
Transforms can be used to encapsulate the various customizations of a single base package that are required by different groups of users. For example, this is useful in organizations where the finance and staff support departments require different installations of a particular product. A product's base package can be available to everyone at one administrative installation point with the appropriate customizations distributed to each group of users separately. 
</li>
<li>
Synchronizing applications across different languages<p>
Transforms are useful for keeping packages authored at widely separated locations in synchronization during authoring. For example, if an upgrade is first developed for an English version of an application that exists in English and French, a transform can be applied to the upgraded English version that converts it into an upgraded French version.
</li>
<li>
Patching applications<p>
Transforms can be employed to apply a minor fix to an application that does not warrant a major upgrade. 
</li>
</ul>
<p>
Merges are useful to development teams because they allow a large application to be divided into smaller parts that can be recombined later.</p>
<p>
A development team might apply a merge operation in the following way:
<ol>
<li>
Separate into smaller groups and work simultaneously on different components of a large application. </li>
<li>
Each development group can then populate its own installation database without being concerned immediately with the other components of the application. </li>
<li>
After the development of a component is complete, the component's database can be merged into the main installation database for the entire application.</li>
</ol>
<p>
Multiple transforms and merges can be applied to a base package and then applied on-the-fly during installation. This extends the capabilities of the installer to create custom packages and provides a mechanism for efficiently assigning the most appropriate installations to different groups of users.</p>
<p>&nbsp;</p>

<h1><a name="_msi_installation_mechanism"></a>Installation Mechanism</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
There are two phases of an installation process: acquisition and execution. A rollback phase may also occur if the installation is unsuccessful.</p>
<p>
The exact installation procedure is determined during the acquisition phase. At the beginning of the acquisition phase, an application or a user instructs Microsoft  Windows  installer to install a feature or an application. The installer complies with this request by beginning the required action sequence. The actions query the database and generate a script that gives a step-by-step procedure for performing the installation. For information on installing an application, see <a href="over_392m.htm">Initializing an Application</a> and <a href="over_37e6.htm">Installing an Application</a>.</p>
<p>
During the execution phase, the installer passes the information to a process with elevated privileges to generate an installation script. The process with elevated privileges then runs the script. On a secure system, this gives a user with limited privileges the ability to instigate an installation without compromising system integrity.</p>
<p>
If an installation is unsuccessful, the installer automatically restores the original state of the computer. When the installer processes the installation script it simultaneously generates a rollback script. In addition to the rollback script, the installer saves a copy of every file it deletes during the installation. These files are kept in a hidden, system directory called Config.msi. Once the installation is complete, the rollback script and the saved files are deleted.</p>
<p>&nbsp;</p>

<h1><a name="_msi_using_windows_installer"></a>Using Windows Installer</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
To add Microsoft  Windows  installer functionality to your application, you can use the installer service functions. Because the installer is a setup utility and a component management system, an application that uses the installer must incorporate the installer service functions as part of its normal operation. The following topics include a sample application and procedures that explain how to implement installer functionality in your application:
<ul>
<li>
<a href="over_2k36.htm">Sample application for the installer</a></li>
<li>
<a href="over_392m.htm">Initializing an application</a></li>
<li>
<a href="over_6gfi.htm">Getting application information</a></li>
<li>
<a href="over_2qcl.htm">Requesting a feature</a></li>
<li>
<a href="over_37e6.htm">Installing an application</a></li>
<li>
<a href="over_3fse.htm">Reinstalling a feature or application</a></li>
<li>
<a href="over_2bck.htm">Installing a missing component</a></li>
<li>
<a href="over_02nb.htm">Upgrading a Feature or Application by Patching</a></li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_initializing_an_application"></a>Initializing an Application</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
To enable the Microsoft  Windows  installer functionality, there are a number of functions an application must call when it is initializing. The following steps describe how to use the installer to initialize an application:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To initialize an application</h5>
<ol>
<li>
Call the <a href="msi_59ph.htm"><b>MsiGetProductCode</b></a> function so the application can identify itself to the installer.<p>
The product code is a required parameter for many installer functions.
</li>
<li>
Call the <a href="msi_6str.htm"><b>MsiGetUserInfo</b></a> function to collect user information the first time the application starts.<p>
If the call to MsiGetUserInfo fails, call the <a href="msi_9crz.htm"><b>MsiCollectUserInfo</b></a> function to collect user information. 
</li>
<li>
Display a default user interface, if necessary, by calling the <a href="msi_2j3d.htm"><b>MsiSetInternalUI</b></a> function. <p>
To author your own user interface, register it with the installer by calling the <a href="msi_5dm1.htm"><b>MsiSetExternalUI</b></a> function.
</li>
<li>
Call the <a href="msi_2ch3.htm"><b>MsiEnableLog</b></a> function to set the logging level. </li>
<li>
Present the user with available features by enumerating the features of your application. You can enumerate features in the following ways:<ul>
<li>
Query the installer feature-by-feature. For example, before the application draws a button or a menu item, the application can call the <a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a> function so the installer can check that the feature is available. </li>
<li>
Enumerate all of the available features at once by calling the <a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a> function. To use this function, the application must call <b>MsiEnumFeatures</b> repeatedly while incrementing an index. </li>
</ul>
</li>
<li>
Get detailed information about the current installation by calling the following enumeration functions repeatedly, incrementing an index variable for each call:<ul>
<li>
Call the <a href="msi_32er.htm"><b>MsiEnumProducts</b></a> function to enumerate products registered with the installer.</li>
<li>
Call the <a href="msi_1mk3.htm"><b>MsiEnumComponents</b></a> function to enumerate components. </li>
<li>
Call the <a href="msi_2veb.htm"><b>MsiEnumComponentQualifiers</b></a> function to enumerate component qualifiers. </li>
<li>
Call the <a href="msi_467n.htm"><b>MsiEnumClients</b></a> function to enumerate the products for a particular component.</li>
</ul>
<p>
If the return value on an enumeration function is ERROR_SUCCESS, there are still more items to be enumerated and the function should be called again with an incremented index variable. If the return value is ERROR_NO_MORE_ITEMS, then all of the items have been enumerated, and the function should not be called again. 
</li>
</ol>
<p>
For more information on initializing an application, see <a href="#_msi_initializing_an_application">Initializing an Application</a> and <a href="over_9jjh.htm">Installation Mechanism</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_getting_application_information"></a>Getting Application Information</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The product database contains information about a product. For more information on obtaining product information with enumeration functions, see <a href="over_392m.htm">Initializing an Application</a>. </p>
<p>
The following steps describe how to get product information:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To get product information</h5>
<ol>
<li>
Verify that a product is installed by calling the <a href="msi_93l1.htm"><b>MsiQueryProductState</b></a> function.</li>
<li>
Open the database and obtain a handle to it by calling the <a href="msi_5f78.htm"><b>MsiOpenProduct</b></a> function.<p>
If the database is contained in an installation package, call the <a href="msi_9n39.htm"><b>MsiOpenPackage</b></a> function.
</li>
<li>
Use the open handle to obtain product properties with the <a href="msi_229l.htm"><b>MsiGetProductProperty</b></a> function, and to obtain descriptive feature information with the <a href="msi_9g4v.htm"><b>MsiGetFeatureInfo</b></a> function.<p>
If you want to obtain product information using the product code, rather than using the open database handle, call the <a href="msi_8wa7.htm"><b>MsiGetProductInfo</b></a> function instead of <b>MsiGetProductProperty</b>.
</li>
<li>
Close an open installation handle by calling the <a href="msi_6g6d.htm"><b>MsiCloseHandle</b></a> function.<p>
The <a href="msi_6nqr.htm"><b>MsiCloseAllHandles</b></a> function is a diagnostic function and should not be used to close handles you know to be open. It is acceptable to call the <b>MsiCloseAllHandles</b> function when the application closes to ensure that all handles have been closed. 
</li>
</ol>
<p>&nbsp;</p>

<h1><a name="_msi_requesting_a_feature"></a>Requesting a Feature</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
There are several functions an application must call to request features. Before requesting a feature, the application must ensure that the feature is installed. For more information on feature requests, see the <a href="over_8oj0.htm">Feature Request Model</a> in <a href="over_8p83.htm">Components and Features</a>. </p>
<p>
The following steps describe how your application requests a feature:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To request a feature</h5>
<ol>
<li>
Indicate your application's intent to use a feature by calling the <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a> function.</li>
<li>
Determine file locations by calling the <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a> function.</li>
<li>
Configure the feature by calling the <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a> function.</li>
<li>
Obtain usage metrics by calling the <a href="msi_7gh1.htm"><b>MsiGetFeatureUsage</b></a> function.</li>
</ol>
<p>
You can also use the <a href="msi_9otw.htm"><b>MsiProvideComponent</b></a> or the <a href="msi_3vn8.htm"><b>MsiProvideQualifiedComponent</b></a> function to request a feature. However, because these functions increment the usage count, use them with caution to prevent inaccurate usage counts. </p>
<p>&nbsp;</p>

<h1><a name="_msi_installing_an_application"></a>Installing an Application</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
You can install entire products with Microsoft  Windows  installer functions. The following steps describe how to install a product:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To install a product</h5>
<ol>
<li>
Run a product through its installation or uninstallation sequence by calling the <a href="msi_75x0.htm"><b>MsiInstallProduct</b></a> function. </li>
<li>
Specify the installation level by calling the <a href="msi_3p9w.htm"><b>MsiConfigureProduct</b></a> function. <p>
You can use the <b>MsiConfigureProduct</b> function to configure an individual component.
</li>
</ol>
<p>
For more information on installing an application, see <a href="over_5id5.htm">Resiliency</a> and <a href="over_9jjh.htm">Installation Mechanism</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_reinstalling_a_feature_or_application"></a>Reinstalling a Feature or Application</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Microsoft  Windows  installer can repair, replace, and verify files contained in an application.  A partial or complete application reinstallation might be required if any files or registry entries associated with any feature have become corrupted or are missing.  </p>
<p>
The following list contains several means of reinstalling a feature or product.  The first two methods have been automated by the installer.
<ul>
<li>
Repair, replace, or verify files by calling the <a href="msi_4ag5.htm"><b>MsiReinstallFeature</b></a> function. </li>
<li>
Reinstall the entire product by calling the <a href="msi_9n78.htm"><b>MsiReinstallProduct</b></a> function.</li>
<li>
Reinstall, replace, or verify files with an Installer UI control button via the <a href="href_8gdw.htm"><b>Reinstall ControlEvent</b></a>.</li>
<li>
Reinstall, replace, or verify files from a command line by setting the <a href="pref_19x5.htm"><b>REINSTALL</b> property</a> and the <a href="pref_7bll.htm"><b>REINSTALLMODE</b> property</a>.</li>
</ul>
<p>
For more information on reinstalling a feature or application, see <a href="over_5id5.htm">Resiliency</a>. </p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To reinstall a product using the installer</h5>
<ol>
<li>
Call <a href="msi_9n78.htm">MsiReinstallProduct</a>.</li>
</ol>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To reinstall a feature using the installer</h5>
<ol>
<li>
Call <a href="msi_4ag5.htm">MsiReinstallFeature</a>.</li>
</ol>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To reinstall a product or feature with an installer user interface</h5>
<ol>
<li>
Add a button to the specified dialog box by adding an entry to the <a href="tref_6nad.htm">Control table</a>.</li>
<li>
Add a <a href="href_0x6c.htm">ReinstallMode ControlEvent</a> to the ControlEvent table, with the Dialog_ and Control_ fields referencing the button control you created in step 1. In the Argument field, enter a string containing the letters corresponding to the reinstall modes you want (the acceptable values for this field are identical to those accepted for the ReinstallMode property). The value in the Ordering column for this event should be 1.</li>
<li>
Add a <a href="href_8gdw.htm">Reinstall ControlEvent</a> event to the <a href="tref_6k11.htm">ControlEvent table</a>, again referencing the same button control. The Argument field for this event will normally be "ALL", to force reinstallation of all features, but you can place the name of a specific feature here. The value in the Ordering column for this event should be 2.</li>
<li>
Add one more event tied to the same button control, to actually initiate the reinstallation. This can be an EndDialog event (with an argument of Return). More typically, however, a NewDialog event would be used here to jump to an Are you sure you want to reinstall? confirmation dialog box. The value in the Ordering column for this event should be 3.<p>
If desired, several Reinstall buttons can be created for a single dialog box, allowing the user to select the type of reinstallation performed. In this case, each button is authored as outlined in the preceding procedure, with a different <a href="href_0x6c.htm">ReinstallMode ControlEvent</a> parameter for each button.
</li>
</ol>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To reinstall a product or feature from a command line</h5>
<p>
Once a particular product has been installed (with some or all of the product's features), a reinstallation can be performed on the command line.  
<ol>
<li>
From the command prompt, specify the <a href="pref_19x5.htm"><b>REINSTALL</b> property</a>.</li>
<li>
From the command prompt, specify the <a href="pref_7bll.htm"><b>REINSTALLMODE </b>property</a>. <p>
Specifying these properties allows the user to reinstall any or all of the product's features. The type of reinstallation can also be specified. For example, you can specify that only those files that are totally missing should be reinstalled, or that only corrupted files (for example, any executable file whose checksum doesn't match the actual file contents) be replaced. Alternatively, you can specify that the fitness of the current installation be verified, without actually repairing any broken or missing files/registry entries. In this case, for all installed features, the installer reports (typically in a log file) the results of any verification that you specify, such as whether there are any missing or corrupt files, any files of the wrong version, or any missing or incorrect registry entries. At any later time, you can then run the installation again to repair any or all of the detected problems. 
</li>
</ol>
<p>&nbsp;</p>

<h1><a name="_msi_upgrading_a_feature_or_application_by_patching"></a>Upgrading a Feature or Application by Patching</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Microsoft  Windows  installer can upgrade an existing application by patching. In the traditional form of an upgrade an entire new version of a product is installed over the old version. Patching is essentially an efficient form of an upgrade because only the individual file bits needed to update the application are changed. To the user this means that the same upgrade involves downloading a much smaller upgrade patch, rather than the entire product, and that customizations are preserved through the upgrade.</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To apply an upgrade to a product by patching</h5>
<ol>
<li>
Specify the full path to the patch package containing the upgrade. <p>
Since the list delimiter for transforms, sources and patches is a semicolon, this character should not be used in these filenames or paths.
</li>
<li value=3>
Specify the path to the product package to receive the upgrade, or choose to have the patch applied to a group of applicable products specified in the <a href="tref_4qxx.htm">Upgrade table</a>.  See previous paragraph.</li>
<li>
Call the <a href="msi_5fe0.htm"><b>MsiApplyPatch</b></a> function.  </li>
</ol>
<p>
'</p>
<p>&nbsp;</p>

<h1><a name="_msi_installing_a_missing_component"></a>Installing a Missing Component</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
If the <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a> function was successful, the key file is present, and the missing file must be a non-key file. Since Microsoft  Windows  installer installs features, not components, the installer resolves which component the file belongs to and installs the feature that requires the least disk space. </p>
<p>
If the <b>MsiGetComponentPath</b> function unexpectedly fails, you must install missing components. The following steps describe how to install missing components:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To install a missing component</h5>
<ul>
<li>
Call the <a href="msi_4k50.htm"><b>MsiInstallMissingComponent</b></a> function if the feature associated with the component is unknown. <p>
Or
<p>
Call the <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a> or <a href="msi_9otw.htm"><b>MsiProvideComponent</b></a> function if the feature associated with the component is known.
</li>
<li>
Call <a href="msi_6vad.htm"><b>MsiInstallMissingFile</b></a> if an application is unable to open a file. </li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_sample_application_for_the_installer"></a>Sample Application for the Installer</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
This following simple application shows how to use many Microsoft  Windows  installer service functions. The sample application takes the package of an installed application at the command line and prints all of the features and components associated with the application.</p>
<pre><code>#include &lt;windows.h&gt;
#include &lt;msi.h&gt;
#include &lt;stdio.h&gt;
#include &lt;stdlib.h&gt;

void ProcessError(UINT uiError,LPTSTR szFunctionName);

#define PATH_BUFFER_SIZE 10  // beginning buffer size for path
#define GUID_LENGTH 39       // includes terminating null

int main(int argc,char *argv[])
{
  DWORD iFeatureIndex=0;      // index for enumerating features
  DWORD iComponentIndex=0;    // index for enumerating components
  DWORD iProductIndex=0;      // index for enumerating products

  LPTSTR lpProductBuf;        // buffer for product code, string GUID
  LPTSTR lpComponentBuf;      // buffer for component code, GUID
  LPTSTR lpFeatureBuf;        // buffer for feature
  LPTSTR lpParentBuf;         // buffer for parent of feature
  LPTSTR lpPathBuf;           // the path to the databases
  LPTSTR lpTempProductBuf;
  
  MSIHANDLE hProduct;         // returned product handle, must be
                              // closed
  INSTALLSTATE isState;       // the install state returned by
                              // MsiGetComponentPath
  
  UINT uiError,uiError2;      // variable to receive errors
    
  DWORD cchProductBufLength;  // number of characters in lpProductBuf
  DWORD cchComponentBufLength;// number of characters in lpComponentBuf
  DWORD cchPathBufLength;     // number of characters in PathBuf
    
  
// allocating space for variables
  
  cchComponentBufLength=GUID_LENGTH;
  cchProductBufLength=GUID_LENGTH;
  cchPathBufLength=PATH_BUFFER_SIZE;
  
  lpFeatureBuf=(LPTSTR) calloc(MAX_FEATURE_CHARS,sizeof(char));
  lpParentBuf=(LPTSTR) calloc(MAX_FEATURE_CHARS,sizeof(char));
  lpPathBuf=(LPTSTR) calloc(PATH_BUFFER_SIZE,sizeof(char));
  
  lpProductBuf=(LPTSTR) calloc(GUID_LENGTH,sizeof(char));
  lpComponentBuf=(LPTSTR) calloc(GUID_LENGTH,sizeof(char));
  lpTempProductBuf=(LPTSTR) calloc(GUID_LENGTH,sizeof(char));
  
  /* determine the current path so that the user doesn't 
have to type it in at the command line */
  
  cchPathBufLength=GetCurrentDirectory(
    cchPathBufLength,
    lpPathBuf);

  /* If the path variable isn't long enough for the path plus the package name, reallocate and try again */
  

  if(cchPathBufLength&gt;PATH_BUFFER_SIZE+1+strlen(argv[1])){
    realloc(lpPathBuf,cchPathBufLength);
    if(cchPathBufLength&gt;PATH_BUFFER_SIZE)
      GetCurrentDirectory(cchPathBufLength,lpPathBuf);
  }

  strcat(lpPathBuf,"\\");
  strcat(lpPathBuf,argv[1]);
  printf ("%s\n",lpPathBuf);
  
  // open the package

  uiError=MsiOpenPackage(lpPathBuf,&amp;hProduct);

  // check for errors

  if (uiError!=ERROR_SUCCESS){
    ProcessError(uiError,"MsiOpenPackage");
    return uiError;
  }
  else
    printf("Package opened\n");
  
/* Many functions require the product code, so you obtain it from 
the ProductCode property. After this function call, the package 
is no longer used. All further information is obtained from the 
configuration database */

  uiError=MsiGetProductProperty(hProduct,
    "ProductCode",
    lpProductBuf,
    &amp;cchProductBufLength);
  
  /* Here you make sure that the product code is properly obtained.  
If there isn't enough room in the variable, you reallocate and try 
again. A while loop is used to ensure that MsiGetProductProperty 
finally does return ERROR_SUCCESS */

  while (uiError!=ERROR_SUCCESS){
    if (ERROR_MORE_DATA==uiError){
      cchProductBufLength++;
      realloc(&amp;lpProductBuf,cchProductBufLength);
      uiError=MsiGetProductProperty(hProduct,
        "ProductCode",
        lpProductBuf,
        &amp;cchProductBufLength);
    }
    else{
      ProcessError(uiError,"MsiGetProductProperty");
      return uiError;
    }
  }
  
  printf("Product code obtained %s\n",lpProductBuf);

  // Here you enumerate all of the features associated with the product

  do{
    uiError=MsiEnumFeatures(lpProductBuf,
      iFeatureIndex,
      lpFeatureBuf,
      lpParentBuf);
    if(ERROR_SUCCESS==uiError){
      printf("Feature: %s\n Parent: %s\n",lpFeatureBuf,lpParentBuf);
      iFeatureIndex++;
    }
  } while (ERROR_SUCCESS==uiError);
  
  if(uiError!=ERROR_NO_MORE_ITEMS){
    ProcessError(uiError,"MsiEnumFeatures");
    return uiError;
  }
  
/* This section enumerates all of the installed components of a 
product and prints a path to their locations. This is more
 complicated than enumerating the features. MsiEnumComponents 
enumerates all of the components present on a particular computer, 
regardless of associated product. You are only interested in the 
components associated with the product given by the product code you 
obtained above. Thus for each component enumerated, you enumerate the 
products that use it. If the product matches the product you are 
interested in, you find the path and print it.
You can use MsiLocateComponent instead of MsiGetComponentPath. In 
fact MsiLocateComponent doesn't require the product code so you could 
eliminate the MsiEnumClients call and list all of the components.  
However, it is possible for two products to use the same component in 
different locations. Without the product code, it is not possible for 
the installer to know which path to return.  For this reason, it is 
recommended that you use MsiGetComponentPath instead of 
MsiLocateComponent. */
  
  do{
    uiError=MsiEnumComponents(iComponentIndex,lpComponentBuf);
    if (ERROR_SUCCESS==uiError){
      iProductIndex=0;
      do{
        uiError2=MsiEnumClients(lpComponentBuf,
          iProductIndex,
          lpTempProductBuf);
        if (!(uiError2==ERROR_SUCCESS||
          uiError2==ERROR_NO_MORE_ITEMS)){
          ProcessError(uiError2,"MsiEnumClients");
          return uiError2;
        }
        iProductIndex++;
        if(0==strcmp(lpTempProductBuf,lpProductBuf)){
          uiError2=ERROR_NO_MORE_ITEMS;          
          isState=MsiGetComponentPath(lpProductBuf,
            lpComponentBuf,
            lpPathBuf,
            &amp;cchPathBufLength);
          while (INSTALLSTATE_MOREDATA==isState){
            lpPathBuf=realloc(lpPathBuf,
              sizeof(char)*cchPathBufLength);
            isState=MsiGetComponentPath(lpProductBuf,
              lpComponentBuf,
              lpPathBuf,
              &amp;cchPathBufLength);
          }
          switch (isState){
          case INSTALLSTATE_LOCAL:
            printf("Locally installed\n");
            break;
          case INSTALLSTATE_SOURCE:
            printf("Installed from source\n");
            break;
          case INSTALLSTATE_SOURCEABSENT:
            printf("Source not available\n");
            break;
          case INSTALLSTATE_DEFAULT:
            printf("Default install state\n");
            break;
          default:
            printf("installstate number:%d\n",isState);
            break;
          }
          printf("Component: %s\nPath: %s\n",lpComponentBuf,lpPathBuf);
        }
      }while(ERROR_SUCCESS==uiError2);
    }
    iComponentIndex++;
  } while (ERROR_SUCCESS==uiError);
  
  if(uiError!=ERROR_NO_MORE_ITEMS){
    ProcessError(uiError,"MsiEnumComponents");
    return uiError;
  }
  
  MsiCloseHandle(hProduct);
  return 0;
}

void ProcessError(UINT uiError,LPTSTR szFunctionName){
  
  printf("An error occurred in %s:",szFunctionName);
  
  switch (uiError){
  case ERROR_BAD_CONFIGURATION:
    printf("The configuration information is corrupt.\n");
    break;
  case ERROR_INSTALL_FAILURE:
    printf("The product could not be opened.\n");
    break;
  case ERROR_INVALID_HANDLE:
    printf("An invalid handle was passed to the function.\n");
    break;
  case ERROR_INVALID_PARAMETER:
    printf("An invalid parameter was passed.\n");
    break;
  case ERROR_UNKNOWN_PRODUCT:
    printf("The specified product is unknown.\n");
    break;
  case ERROR_ACCESS_DENIED:
    printf("Access is denied.\n");
    break;
  default:
    printf("Error number: %d\n",uiError);
    break;
  }
  return;
}
 </code></pre>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_installer_function_reference"></a>Installer Function Reference</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
To enable the Microsoft  Windows  installer in your application, you must use the installation functions. This topic lists these functions by category.</p>

<h4><a name="_msi_user_interface_and_logging_functions"></a>User Interface and Logging Functions</h4>
<p>
You can use the following user interface and logging functions in your application:</p>
<p>
<a href="msi_2j3d.htm"><b>MsiSetInternalUI</b></a></p>
<p>
<a href="msi_5dm1.htm"><b>MsiSetExternalUI</b></a></p>
<p>
<a href="msi_2ch3.htm"><b>MsiEnableLog</b></a></p>

<h4><a name="_msi_handle_management_functions"></a>Handle Management Functions</h4>
<p>
You can use the following handle management functions in your application:</p>
<p>
<a href="msi_6g6d.htm"><b>MsiCloseHandle</b></a></p>
<p>
<a href="msi_6nqr.htm"><b>MsiCloseAllHandles</b></a></p>

<h4><a name="_msi_installation_and_configuration_functions"></a>Installation and Configuration Functions</h4>
<p>
You can use the following installation and configuration functions in your application:</p>
<p>
<a href="msi_75x0.htm"><b>MsiInstallProduct</b></a></p>
<p>
<a href="msi_3p9w.htm"><b>MsiConfigureProduct</b></a></p>
<p>
<a href="msi_9n78.htm"><b>MsiReinstallProduct</b></a></p>
<p>
<a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a></p>
<p>
<a href="msi_4ag5.htm"><b>MsiReinstallFeature</b></a></p>
<p>
<a href="msi_4k50.htm"><b>MsiInstallMissingComponent</b></a></p>
<p>
<a href="msi_6vad.htm"><b>MsiInstallMissingFile</b></a></p>

<h4><a name="_msi_component_specific_functions"></a>Component-Specific Functions</h4>
<p>
You can use the following functions to provide components in your application:</p>
<p>
<a href="msi_9otw.htm"><b>MsiProvideComponent</b></a></p>
<p>
<a href="msi_3vn8.htm"><b>MsiProvideQualifiedComponent</b></a></p>
<p>
You can use the following functions to locate components in your application. The state of the feature being used should have been checked previously:</p>
<p>
<a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a></p>
<p>
<a href="msi_7o8k.htm"><b>MsiLocateComponent</b></a></p>

<h4><a name="_msi_application_only_functions"></a>Application-Only Functions</h4>
<p>
Your application can use the following application-only functions:</p>
<p>
<a href="msi_9crz.htm"><b>MsiCollectUserInfo</b></a></p>
<p>
<a href="msi_3ckl.htm"><b>MsiUseFeature</b></a></p>
<p>
<a href="msi_59ph.htm"><b>MsiGetProductCode</b></a></p>

<h4><a name="_msi_system_status_functions"></a>System Status Functions</h4>
<p>
You can use the following functions to query the status of the system:</p>
<p>
<a href="msi_32er.htm"><b>MsiEnumProducts</b></a></p>
<p>
<a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a></p>
<p>
<a href="msi_1mk3.htm"><b>MsiEnumComponents</b></a></p>
<p>
<a href="msi_467n.htm"><b>MsiEnumClients</b></a></p>
<p>
<a href="msi_2veb.htm"><b>MsiEnumComponentQualifiers</b></a></p>
<p>
<a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a></p>
<p>
<a href="msi_93l1.htm"><b>MsiQueryProductState</b></a></p>
<p>
<a href="msi_7gh1.htm"><b>MsiGetFeatureUsage</b></a></p>
<p>
<a href="msi_8wa7.htm"><b>MsiGetProductInfo</b></a></p>
<p>
<a href="msi_6str.htm"><b>MsiGetUserInfo</b></a></p>

<h4><a name="_msi_product_query_functions"></a>Product Query Functions</h4>
<p>
You can use the following functions to query the product: </p>
<p>
<a href="msi_5f78.htm"><b>MsiOpenProduct</b></a></p>
<p>
<a href="msi_9n39.htm"><b>MsiOpenPackage</b></a></p>
<p>
<a href="msi_229l.htm"><b>MsiGetProductProperty</b></a></p>
<p>
<a href="msi_9g4v.htm"><b>MsiGetFeatureInfo</b></a></p>

<h4><a name="_msi_patching_functions"></a>Patching Functions</h4>
<p>
You can use the following functions to patch existing products.</p>
<p>
<a href="msi_5fe0.htm"><b>MsiApplyPatch</b></a></p>
<h4>Database Access Reference Functions</h4>
<p>
In addition to the installer functions listed above, you can manipulate information in the installation database by using the database access functions described in the <a href="qref_9okl.htm">Database Access Reference</a> section. </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiapplypatch"></a>MsiApplyPatch</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
For each product listed by the patch package as eligible to receive the patch, the <b>MsiApplyPatch</b> function invokes an installation and sets the <a href="pref_3wc9.htm">PATCH property</a> to the path of the patch package.</p>
<pre><code><b>UINT WINAPI MsiApplyPatch(
</b>  <b>LPCTSTR</b> <i>szPatchPackage</i><b>,</b>      // location of the patch package
  <b>LPCTSTR</b> <i>szInstallPackage</i><b>,</b>    // location of product to be patched 
                                // &lt;optional&gt;
  <b>INSTALLTYPE</b> <i>eInstallType</i><b>,</b>     // type of install to patch
  <b>LPCTSTR</b> <i>szCommandLine </i>       // command line &lt;property settings&gt;
<b>); </b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szPatchPackage</i></dt>
<dd>
Specifies the full path to the patch package.</dd>
<dt>
<i>szInstallPackage</i></dt>
<dd>
Specifies a path to a product to be patched. This is an optional parameter and if omitted the patch is applied to every product listed in the patch package as eligible to receive the patch.</dd>
<dt>
<i>eInstallType</i></dt>
<dd>
This parameter specifies the type of installation to patch. A value of 1 for INSTALLTYPE_NETWORK_IMAGE sets this for a network installation. The eInstallType parameter is ignored if szInstallPackage is omitted.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=52%>Type of Installation</th>
<th align=left width=48%>Meaning</th>
</tr>
<tr valign=top>
<td width=52%>INSTALLTYPE_NETWORK_IMAGE</td>
<td width=48%>Indicates a network installation</td>
</tr>
</table><br>

</dd>
<dt>
<i>szCommandLine</i></dt>
<dd>
Specifies command line property settings.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_INSTALL_PACKAGE*</dt>
<dd>
These errors may indicate an error with the patch package or the install package.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<p>&nbsp;</p>

<h1><a name="_msi_msicloseallhandles"></a>MsiCloseAllHandles</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiCloseAllHandles</b> function closes all open installation handles in the process. This is a diagnostic function and should not be used for cleanup.</p>
<pre><code><b>UINT MsiCloseAllHandles();
</b> </code></pre>
<h4>Parameters</h4>
<p>
None</p>
<h4>Return Values</h4>
<p>
This function returns 0 if all handles are closed. Otherwise, the function returns the number of handles open prior to its call.</p>
<h4>Remarks</h4>
<p>
MsiCloseAllHandles will only close handles allocated by the calling thread, and will not affect handles allocated by other threads, such as the install handle passed to custom actions.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_handle_management_functions">Handle Management Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiclosehandle"></a>MsiCloseHandle</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiCloseHandle</b> function closes an open installation handle.</p>
<pre><code><b>UINT MsiCloseHandle(
</b>  <b>MSIHANDLE</b> <i>hAny</i>    // Installer handle
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>hAny</i></dt>
<dd>
Specifies any open installation handle.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_HANDLE</dt>
<dd>
An invalid handle was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function succeeded.
</dd>
</dl>
<h4>Remarks</h4>
<p>
MsiCloseHandle must be called from the same thread that requested the creation of the handle.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_handle_management_functions">Handle Management Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msicollectuserinfo"></a>MsiCollectUserInfo</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiCollectUserInfo</b> function obtains and stores the user information and product ID from an installation wizard.</p>
<pre><code><b>UINT MsiCollectUserInfo(
</b>  <b>LPCTSTR</b> <i>szProduct</i>    // product code
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code of the product for which the user information is collected.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function succeeded.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiCollectUserInfo</b> function is typically called by an application during the first run of the application. The application first calls <a href="msi_6str.htm">MsiGetUserInfo</a>. If that call fails, the application calls <b>MsiCollectUserInfo</b>. <b>MsiCollectUserInfo</b> opens the product's installation package and invokes a wizard sequence that collects user information. Upon completion of the sequence, user information is registered. Since this API requires an authored user interface, the user interface level should be set to full by calling <a href="msi_2j3d.htm">MsiSetInternalUI</a> as INSTALLUILEVEL_FULL..</p>
<p>
The <b>MsiCollectUserInfo</b> invokes a FirstRun action. </p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_application_only_functions">Application-Only Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiconfigurefeature"></a>MsiConfigureFeature</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiConfigureFeature</b> function configures the installed state for a product feature.</p>
<pre><code><b>UINT MsiConfigureFeature(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>          // product code
  <b>LPCTSTR</b> <i>szFeature</i><b>,</b>          // feature ID
  <b>INSTALLSTATE</b> <i>eInstallState</i>  // install state
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product to be configured. </dd>
<dt>
<i>szFeature</i></dt>
<dd>
Specifies the feature ID for the feature to be configured.</dd>
<dt>
<i>eInstallState</i></dt>
<dd>
Specifies the installation state for the feature. This parameter must be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Value</th>
<th align=left width=56%>Meaning</th>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_ADVERTISE</td>
<td width=56%>The feature is advertised</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_LOCAL</td>
<td width=56%>The feature is installed locally.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_ABSENT</td>
<td width=56%>The feature is uninstalled.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_SOURCE</td>
<td width=56%>The feature is installed to run from source.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_DEFAULT</td>
<td width=56%>The feature is installed to its default location.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function succeeded.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiconfigureproduct"></a>MsiConfigureProduct</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiConfigureProduct</b> function installs or uninstalls a product.</p>
<pre><code><b>UINT MsiConfigureProduct(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>            // product code
  <b>int</b> <i>iInstallLevel</i><b>,</b>            // install level
  <b>INSTALLSTATE</b> <i>eInstallState</i>    // install state
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product to be configured.</dd>
<dt>
<i>iInstallLevel</i></dt>
<dd>
Specifies how much of the product should be installed when installing the product to its default state. The <i>iInstallLevel</i> parameter will be ignored, and all features will be installed, if the <i>eInstallState</i> parameter is set to any other value than INSTALLSTATE_DEFAULT.
<p>
This parameter can be one of the following values.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=46%>Value</th>
<th align=left width=54%>Meaning</th>
</tr>
<tr valign=top>
<td width=46%>INSTALLLEVEL_DEFAULT </td>
<td width=54%>The authored default features are installed.</td>
</tr>
<tr valign=top>
<td width=46%>INSTALLLEVEL_MINIMUM </td>
<td width=54%>Only the required features are installed. You can specify a value between INSTALLLEVEL_MINIMUM and INSTALLLEVEL_MAXIMUM to install a subset of available features.</td>
</tr>
<tr valign=top>
<td width=46%>INSTALLLEVEL_MAXIMUM </td>
<td width=54%>All features are installed. You can specify a value between INSTALLLEVEL_MINIMUM and INSTALLLEVEL_MAXIMUM to install a subset of available features.</td>
</tr>
</table><br>

</dd>
<dt>
<i>eInstallState</i></dt>
<dd>
Specifies the installation state for the product. This parameter can be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Value</th>
<th align=left width=56%>Meaning</th>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_LOCAL</td>
<td width=56%>The product is installed locally.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_ABSENT</td>
<td width=56%>The product is uninstalled.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_SOURCE</td>
<td width=56%>The product is installed to run from source.</td>
</tr>
<tr valign=top>
<td width=44%>INSTALLSTATE_DEFAULT</td>
<td width=56%>The product is installed to its default location.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function succeeded.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiConfigureProduct </b>function displays the user interface using the current settings. User interface settings can be changed with <a href="msi_2j3d.htm"><b>MsiSetInternalUI</b></a> and <a href="msi_5dm1.htm"><b>MsiSetExternalUI</b></a>.</p>
<p>
The <i>iInstallLevel </i>parameter will be ignored, and all features of the product will be installed, if the <i>eInstallState</i> parameter is set to any other value than INSTALLSTATE_DEFAULT. To control the installation of individual features when the <i>eInstallState</i> parameter is not set to INSTALLSTATE_DEFAULT use <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a>.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienablelog"></a>MsiEnableLog</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnableLog</b> function sets the log mode for all installations that are initiated in the calling process.</p>
<pre><code><b>UINT MsiEnableLog(
  DWORD </b><i>dwLogMode</i><b>,     // </b>flags designating operations to report
<b>  LPCTSTR </b><i>szLogFile</i><b>,   // </b>log file or NULL for external handler
<b>  BOOL </b><i>fAppend</i><b>         // </b>value to indicate append mode
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>dwLogMode</i></dt>
<dd>
Specifies the log mode. This parameter can be one or more of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=60%>Value</th>
<th align=left width=40%>Meaning</th>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_OUTOFMEMORY</td>
<td width=40%>The out-of-memory error messages are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_ERROR</td>
<td width=40%>The error messages are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_WARNING</td>
<td width=40%>The warning messages are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_USER</td>
<td width=40%>The user requests are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_INFO</td>
<td width=40%>The status messages that are not displayed are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_COMMONDATA</td>
<td width=40%>The parameters for user-interface initialization are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_RESERVED</td>
<td width=40%>Reserved for future use.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_ACTIONSTART</td>
<td width=40%>The start of new installation actions are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_ACTIONDATA</td>
<td width=40%>The data record with the installation action is logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_PROPERTYDUMP </td>
<td width=40%>The property values at termination are logged.</td>
</tr>
<tr valign=top>
<td width=60%>INSTALLLOGMODE_FILESINUSE </td>
<td width=40%>List of files that need to be replaced.</td>
</tr>
</table><br>

</dd>
<dt>
<i>szLogFile</i></dt>
<dd>
Specifies the string that holds the full path to the log file. The file is created if it does not exist.</dd>
<dt>
<i>fAppend</i></dt>
<dd>
Specifies a Boolean value. This value is set to TRUE to append an existing file, and it is set to FALSE to replace the contents.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid log mode was specified.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function succeeded.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_user_interface_and_logging_functions">Interface and Logging Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienumclients"></a>MsiEnumClients</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnumClients</b> function enumerates the clients for a given installed component. The function retrieves one product code each time it is called.</p>
<pre><code><b>UINT MsiEnumClients(
</b>  <b>LPCTSTR</b> <i>szComponent</i><b>,</b> // component code, string GUID
  <b>DWORD</b> <i>iProductIndex</i><b>,</b> // 0-based index into client products
  <b>LPTSTR</b> <i>lpProductBuf</i>  // buffer to receive GUID
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies the component whose clients are to be enumerated.</dd>
<dt>
<i>iProductIndex</i></dt>
<dd>
Specifies the index of the client to retrieve. This parameter should be zero for the first call to the <b>MsiEnumClients</b> function and then incremented for subsequent calls. Because clients are not ordered, any new client has an arbitrary index. This means that the function can return clients in any order.</dd>
<dt>
<i>lpProductBuf</i></dt>
<dd>
Pointer to a buffer that receives the product code. This buffer must be 39 characters long. The first 38 characters are for the GUID, and the last character is for the terminating NULL character.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_NO_MORE_ITEMS</dt>
<dd>
There are no clients to return.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
A value was enumerated.</dd>
<dt>
ERROR_UNKNOWN_COMPONENT</dt>
<dd>
The specified component is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
To enumerate clients, an application should initially call the <b>MsiEnumClients</b> function with the <i>iProductIndex</i> parameter set to zero. The application should then increment the <i>iProductIndex</i> parameter and call <b>MsiEnumClients</b> until there are no more clients (that is, until the function returns ERROR_NO_MORE_ITEMS).</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienumcomponentqualifiers"></a>MsiEnumComponentQualifiers</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnumComponentQualifiers</b> function enumerates the advertised  qualifiers for the given component. This function retrieves one qualifier each time it is called.</p>
<pre><code><b>UINT MsiEnumComponentQualifiers(
</b>  <b>LPTSTR</b> <i>szComponent</i><b>,</b>           // component ID 
  <b>DWORD</b> <i>iIndex</i><b>,</b>                 // 0-based index into component qualifiers
  <b>LPTSTR</b> <i>lpQualifierBuf</i><b>,</b>        // buffer to return qualifier
  <b>DWORD</b> <i>*pcchQualifierBuf</i><b>,</b>      // in/out qualifier buffer character count
  <b>LPTSTR</b> <i>lpApplicationDataBuf</i><b>,</b>  // buffer to return application-registered data
  <b>DWORD</b> <i>*pcchApplicationDataBuf</i> // in/out <i>lpApplicationDataBuf</i> character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies component whose qualifiers are to be enumerated.</dd>
<dt>
<i>iIndex</i></dt>
<dd>
Specifies the index of the qualifier to retrieve. This parameter should be zero for the first call to the <b>MsiEnumComponentQualifiers</b> function and then incremented for subsequent calls. Because qualifiers are not ordered, any new qualifier has an arbitrary index. This means that the function can return qualifiers in any order. </dd>
<dt>
<i>lpQualifierBuf</i></dt>
<dd>
Pointer to a buffer that receives the qualifier code.</dd>
<dt>
<i>pcchQualifierBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpQualifierBuf</i> parameter. On input this size should include the terminating NULL character. On return, the value does not include the NULL character.</dd>
<dt>
<i>lpApplicationDataBuf</i></dt>
<dd>
Pointer to a buffer that receives the application registered data for the qualifier. This parameter can be NULL.</dd>
<dt>
<i>pcchApplicationDataBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpApplicationDataBuf</i> parameter. On input this size should include the terminating NULL character. On return, the value does not include the NULL character. This parameter can be NULL only if the <i>lpApplicationDataBuf</i> parameter is NULL.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_MORE_DATA</dt>
<dd>
A buffer is to small to hold the requested data.</dd>
<dt>
ERROR_NO_MORE_ITEMS</dt>
<dd>
There are no qualifiers to return.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
A value was enumerated.</dd>
<dt>
ERROR_UNKNOWN_COMPONENT</dt>
<dd>
The specified component is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
To enumerate qualifiers, an application should initially call the <b>MsiEnumComponentQualifiers</b> function with the <i>iIndex</i> parameter set to zero. The application should then increment the <i>iIndex</i> parameter and call <b>MsiEnumComponentQualifiers</b> until there are no more products (that is, until the function returns ERROR_NO_MORE_ITEMS).</p>
<p>
When <b>MsiEnumComponentQualifiers</b> returns, the <i>pcchQualifierBuf</i> parameter contains the length of the qualifier string stored in the buffer. The count returned does not include the terminating null character. If the buffer is not big enough, <b>MsiEnumComponentQualifiers</b> returns ERROR_MORE_DATA, and this parameter contains the size of the string, in characters, without counting the NULL character. The same mechanism applies to <i>pcchDescriptionBuf.</i></p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienumcomponents"></a>MsiEnumComponents</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnumComponents</b> function enumerates the installed components for all products. This function retrieves one component code each time it is called.</p>
<pre><code><b>UINT MsiEnumComponents(
</b>  <b>DWORD</b> <i>iComponentIndex</i><b>,</b> // 0-based index into installed components
  <b>LPTSTR</b> <i>lpComponentBuf</i>  // buffer of char count: 39
                         // (size of string GUID)
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>iComponentIndex</i></dt>
<dd>
Specifies the index of the component to retrieve. This parameter should be zero for the first call to the <b>MsiEnumComponents</b> function and then incremented for subsequent calls. Because components are not ordered, any new component has an arbitrary index. This means that the function can return components in any order. </dd>
<dt>
<i>lpComponentBuf</i></dt>
<dd>
Pointer to a buffer that receives the component code.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_NO_MORE_ITEMS </dt>
<dd>
There are no componets to return.</dd>
<dt>
ERROR_SUCCESS </dt>
<dd>
A value was enumerated.
</dd>
</dl>
<h4>Remarks</h4>
<p>
To enumerate components, an application should initially call the <b>MsiEnumComponents</b> function with the <i>iComponentIndex</i> parameter set to zero. The application should then increment the <i>iComponentIndex</i> parameter and call <b>MsiEnumComponents</b> until there are no more components (that is, until the function returns ERROR_NO_MORE_ITEMS).</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienumfeatures"></a>MsiEnumFeatures</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnumFeatures</b> function enumerates the published features for a given product. This function retrieves one feature ID each time it is called.</p>
<pre><code><b>UINT MsiEnumFeatures(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>     // product code, string GUID
  <b>DWORD</b> <i>iFeatureIndex</i><b>,</b>   // 0-based index into published features
  <b>LPTSTR</b> <i>lpFeatureBuf</i><b>,</b>   // buffer for feature
  <b>LPTSTR </b><i>lpParentBuf     </i>// buffer for parent of feature
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product whose features are to be enumerated.</dd>
<dt>
<i>iFeatureIndex</i></dt>
<dd>
Specifies the index of the feature to retrieve. This parameter should be zero for the first call to the <b>MsiEnumFeatures</b> function and then incremented for subsequent calls. Because features are not ordered, any new feature has an arbitrary index. This means that the function can return features in any order. </dd>
<dt>
<i>lpFeatureBuf</i></dt>
<dd>
Pointer to a buffer that receives the feature ID. Must be sized to hold a string of length <b>MAX_FEATURE_CHARS</b>.</dd>
<dt>
<i>lpParentBuf</i></dt>
<dd>
Pointer to a buffer that receives the feature ID of the parent of the feature. Must be sized to hold a string of length <b>MAX_FEATURE_CHARS</b>.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_NO_MORE_ITEMS </dt>
<dd>
There are no features to return.</dd>
<dt>
ERROR_SUCCESS </dt>
<dd>
A value was enumerated.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The specified product is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
To enumerate features, an application should initially call the <b>MsiEnumFeatures</b> function with the <i>iFeatureIndex</i> parameter set to zero. The application should then increment the <i>iFeatureIndex</i> parameter and call <b>MsiEnumFeatures</b> until there are no more features (that is, until the function returns ERROR_NO_MORE_ITEMS).</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msienumproducts"></a>MsiEnumProducts</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiEnumProducts</b> function enumerates advertising products. The function retrieves one product code each time it is called.</p>
<pre><code><b>UINT MsiEnumProducts(
</b>  <b>DWORD</b> <i>iProductIndex</i><b>,</b> // 0-based index into registered products
  <b>LPTSTR</b> <i>lpProductBuf</i>  // buffer to receive GUID
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>iProductIndex</i></dt>
<dd>
Specifies the index of the product to retrieve. This parameter should be zero for the first call to the <b>MsiEnumProducts</b> function and then incremented for subsequent calls. Because products are not ordered, any new product has an arbitrary index. This means that the function can return products in any order. </dd>
<dt>
<i>lpProductBuf</i></dt>
<dd>
Pointer to a buffer that receives the product code. This buffer must be 39 characters long. The first 38 characters are for the GUID, and the last character is for the terminating NULL character.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_NO_MORE_ITEMS </dt>
<dd>
There are no products to return.</dd>
<dt>
ERROR_SUCCESS </dt>
<dd>
A value was enumerated.
</dd>
</dl>
<h4>Remarks</h4>
<p>
To enumerate products, an application should initially call the <b>MsiEnumProducts</b> function with the <i>iProductIndex</i> parameter set to zero. The application should then increment the <i>iProductIndex</i> parameter and call <b>MsiEnumProducts</b> until there are no more products (until the function returns ERROR_NO_MORE_ITEMS).</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetcomponentpath"></a>MsiGetComponentPath</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetComponentPath</b> function returns the full path to an installed component. If the key path for the component is a registry key then the registry key is returned.</p>
<pre><code><b>INSTALLSTATE MsiGetComponentPath(
  LPCTSTR </b><i>szProduct</i><b>,   </b>//<b> </b>product code for client product
  <b>LPCTSTR</b> <i>szComponent</i><b>,</b> // component ID
  <b>LPTSTR</b> <i>lpPathBuf</i><b>,</b>    // returned path
  <b>DWORD</b> <i>*pcchBuf</i>       // in/out buffer character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the client product.</dd>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies the component ID of the component to be located.</dd>
<dt>
<i>lpPathBuf</i></dt>
<dd>
Pointer to a variable that receives the path to the component. This parameter can be NULL.</dd>
<dt>
<i>pcchBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpPathBuf</i> parameter. 
<p>
If <i>lpPathBuf</i> is NULL, <i>pcchBuf</i> can be NULL. 

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INSTALL_NOTUSED</dt>
<dd>
The component being requested is disabled on the computer.</dd>
<dt>
INSTALLSTATE_ABSENT</dt>
<dd>
The component is not installed.</dd>
<dt>
INSTALLSTATE_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
INSTALLSTATE_INVALIDARG</dt>
<dd>
One of the function parameters is invalid.</dd>
<dt>
INSTALLSTATE_LOCAL</dt>
<dd>
The component is installed locally.</dd>
<dt>
INSTALLSTATE_SOURCE</dt>
<dd>
The component is installed to run from source.</dd>
<dt>
INSTALLSTATE_SOURCEABSENT</dt>
<dd>
The component source is inaccessible.</dd>
<dt>
INSTALLSTATE_UNKNOWN</dt>
<dd>
The product code or component ID is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Upon success of the <b>MsiGetComponentPath</b> function, the <i>pcchBuf</i> parameter contains the length of the string in <i>lpPathBuf</i>.</p>
<p>
The <b>MsiGetComponentPath</b> function might return INSTALLSTATE_ABSENT or INSTALL_STATE_UNKNOWN, for the following reasons:
<ul>
<li>
INSTALLSTATE_ABSENT<p>
The application did not properly ensure that the feature was installed by calling <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a> and, if necessary, <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a>. 
</li>
<li>
INSTALLSTATE_UNKNOWN <p>
The feature is not published. The application should have determined this earlier by calling <a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a> or <a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a>.<b> </b>The application makes these calls while it initializes. An application should only use features that are known to be published. Since INSTALLSTATE_UNKNOWN should have been returned by <b>MsiUseFeature</b> as well, either <b>MsiUseFeature</b> was not called, or its return value was not properly checked.
</li>
</ul>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_component_specific_functions">Component-Specific Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetfeatureinfo"></a>MsiGetFeatureInfo</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetFeatureInfo</b> function returns descriptive information for a feature.</p>
<pre><code><b>UINT MsiGetFeatureInfo(
  MSIHANDLE</b> <i>hProduct</i><b>,</b>  // product handle obtained from <b>MsiOpenProduct</b>
<b>  LPCTSTR</b> <i>szFeature</i><b>,</b>   // feature name
<b>  DWORD</b> <i>*lpAttributes</i><b>,</b> // attribute flags
<b>  LPTSTR</b> <i>lpTitleBuf</i><b>,</b>   // localized name
<b>  DWORD</b> <i>*pcchTitleBuf</i><b>,</b> // in/out buffer character count
<b>  LPTSTR</b> <i>lpHelpBuf</i><b>,</b>    // description
<b>  DWORD</b> <i>*pcchHelpBuf   </i>// in/out buffer character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>hProduct</i></dt>
<dd>
Handle to the product that owns the feature. This handle is obtained from <a href="msi_5f78.htm"><b>MsiOpenProduct</b></a>.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Specifies the feature code for the feature about which information should be returned.</dd>
<dt>
<i>lpAttributes</i></dt>
<dd>
Specifies the attribute flags. Must be one or more of the following.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=81%>Flag</th>
<th align=left width=19%>Value</th>
</tr>
<tr valign=top>
<td width=81%>INSTALLFEATUREATTRIBUTE_FAVORLOCAL</td>
<td width=19%>1 &lt;&lt; 0</td>
</tr>
<tr valign=top>
<td width=81%>INSTALLFEATUREATTRIBUTE_FAVORSOURCE</td>
<td width=19%>1 &lt;&lt; 1</td>
</tr>
<tr valign=top>
<td width=81%>INSTALLFEATUREATTRIBUTE_FOLLOWPARENT</td>
<td width=19%>1 &lt;&lt; 2</td>
</tr>
<tr valign=top>
<td width=81%>INSTALLFEATUREATTRIBUTE_FAVORADVERTISE</td>
<td width=19%>1 &lt;&lt; 3</td>
</tr>
<tr valign=top>
<td width=81%>INSTALLFEATUREATTRIBUTE_DISALLOWADVERTISE</td>
<td width=19%>1 &lt;&lt; 4</td>
</tr>
</table><br>

</dd>
</dl>
<p>
For information on how these flags work together, see the <a href="tref_0a91.htm">Feature table</a>.
<dl>
<dt>
<i>lpTitleBuf</i></dt>
<dd>
Pointer to a buffer to receive the localized descriptive name of the feature.</dd>
<dt>
<i>pcchTitleBuf</i></dt>
<dd>
As input, the size of <i>lpTitleBuf</i>. As output, the number of characters returned in <i>lpTitleBuf.</i></dd>
<dt>
<i>lpHelpBuf</i></dt>
<dd>
Pointer to a buffer to receive the localized descriptive name of the feature.</dd>
<dt>
<i>pcchHelpBuf</i></dt>
<dd>
As input, the size of <i>lpHelpBuf</i>. As output, the number of characters returned in <i>lpHelpBuf.</i>
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_HANDLE</dt>
<dd>
The product handle is invalid.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
One of the parameters is invalid.</dd>
<dt>
ERROR_MORE_DATA</dt>
<dd>
A buffer is too small to hold the requested data.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function returned successfully.</dd>
<dt>
ERROR_UNKNOWN_FEATURE</dt>
<dd>
The feature is not known.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The buffer sizes for the <b>MsiGetFeatureInfo </b>function should include an extra character for the terminating NULL character upon input. If a buffer is too small, the returned string will be truncated with NULL, and the buffer size will contain the number of characters in the whole string, not including the terminating NULL.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_product_query_functions">Product Query Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetfeatureusage"></a>MsiGetFeatureUsage</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetFeatureUsage</b> returns the usage metrics for a product feature.</p>
<pre><code><b>UINT MsiGetFeatureUsage(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>    // product code
  <b>LPCTSTR</b> <i>szFeature</i><b>,</b>    // feature ID
  <b>DWORD *</b><i>pdwUseCount</i><b>,</b>   // returned use count
  <b>WORD *</b>pwDateUsed      // last date used
<b>)</b>;
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product containing the feature.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Specifies the feature code for the feature for which metrics are to be returned.</dd>
<dt>
<i>pdwUseCount</i></dt>
<dd>
Indicates the number of times the feature has been used.</dd>
<dt>
<i>pwDateUsed</i></dt>
<dd>
Specifies the date that the feature was last used. The date is in the MS-DOS  date format, as shown in the following table.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=10%>Bits</th>
<th align=left width=90%>Contents</th>
</tr>
<tr valign=top>
<td width=10%>0-4</td>
<td width=90%>Day of the month (1-31)</td>
</tr>
<tr valign=top>
<td width=10%>5-8</td>
<td width=90%>Month (1 = January, 2 = February, and so on)</td>
</tr>
<tr valign=top>
<td width=10%>9-15</td>
<td width=90%>Year offset from 1980 (add 1980 to get actual year)</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
No usage information is available or the product or feature is invalid.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetproductcode"></a>MsiGetProductCode</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetProductCode</b> function returns the product code of an application by using the component code of an installed or advertised component of the application. During initialization, an application must determine under which product code it has been installed or advertised.</p>
<pre><code><b>UINT MsiGetProductCode(
</b>  <b>LPCTSTR</b> <i>szComponent</i><b>,</b>  // component code for application
  <b>LPTSTR</b> <i>lpProductBuf</i>   // buffer to receive GUID
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szComponent</i></dt>
<dd>
This parameter specifies the component code of a component that has been installed or advertised by the application. This will be typically the component code of the component containing the executable file of the application.</dd>
<dt>
<i>lpProductBuf</i></dt>
<dd>
Pointer to a buffer that receives the product code. This buffer must be 39 characters long. The first 38 characters are for the GUID, and the last character is for the terminating NULL character.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The product code could not be determined.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_COMPONENT</dt>
<dd>
The specified component is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
During initialization, an application must determine the product code under which it was installed. An application can be part of different products in different installations. For example, an application can be part of a suite of applications, or it can be installed by itself. </p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_application_only_functions">Application-Only Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetproductinfo"></a>MsiGetProductInfo</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetProductInfo</b> function returns product information for published and installed products.</p>
<pre><code><b>INSTALLSTATE MsiGetProductInfo(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>   // product code
  <b>LPCTSTR</b> <i>szProperty</i><b>,</b>  // product property
  <b>LPTSTR</b> <i>lpValueBuf</i><b>,</b>   // buffer to return property value
  <b>DWORD</b> <i>*pcchValueBuf</i>  // in/out buffer character count, 
                       // including NULL
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product.</dd>
<dt>
<i>szProperty</i></dt>
<dd>
Specifies the property to be retrieved. The properties in the following list can only be retrieved from applications that are already installed.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=75%>Installed Properties</th>
<th align=left width=25%>Description</th>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_INSTALLEDPRODUCTNAME</td>
<td width=25%>Installed product name</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_VERSIONSTRING</td>
<td width=25%>Product version</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_HELPLINK</td>
<td width=25%>Support link</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_HELPTELEPHONE</td>
<td width=25%>Support telephone</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_INSTALLLOCATION</td>
<td width=25%>Installation location</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_INSTALLSOURCE</td>
<td width=25%>Installation source</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_INSTALLDATE</td>
<td width=25%>Installation date</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_PUBLISHER</td>
<td width=25%>Publisher</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_LOCALPACKAGE</td>
<td width=25%>Local cached package</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_URLINFOABOUT</td>
<td width=25%>URL information</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_URLUPDATEINFO</td>
<td width=25%>URL update information</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_VERSIONMINOR</td>
<td width=25%>Minor product version</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_VERSIONMAJOR</td>
<td width=25%>Major product version</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_PACKAGECODE</td>
<td width=25%>Identifier of package product was installed from</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_VERSION</td>
<td width=25%>Product <p>
version</p>
</td>
</tr>
</table><br>

</dd>
</dl>
<p>
The properties in the following list can also be retrieved from applications that are advertised.</p>
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=75%>Advertised Properties</th>
<th align=left width=25%>Description</th>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_TRANSFORMS</td>
<td width=25%>Transforms</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_LANGUAGE</td>
<td width=25%>Product language</td>
</tr>
<tr valign=top>
<td width=75%>INSTALLPROPERTY_PRODUCTNAME</td>
<td width=25%>Human readable product name</td>
</tr>
</table><br>
<dl>
<dt>
<i>lpValueBuf</i></dt>
<dd>
Pointer to a buffer that receives the property value. This parameter can be NULL.</dd>
<dt>
<i>pcchValueBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpValueBuf</i> parameter. This size should include the terminating NULL character. 
<p>
If <i>lpValueBuf</i> is NULL, <i>pcchValueBuf</i> can be NULL.

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_MORE_DATA</dt>
<dd>
A buffer is too small to hold the requested data.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The product is unadvertised or uninstalled.</dd>
<dt>
ERROR_UNKNOWN_PROPERTY</dt>
<dd>
The property is unrecognized.
</dd>
</dl>
<h4>Remarks</h4>
<p>
When the <b>MsiGetProductInfo </b>function returns, the <i>pcchValueBuf</i> parameter contains the length of the class string stored in the buffer. The count returned does not include the terminating NULL character. If the buffer is not big enough, <b>MsiGetProductInfo</b> returns ERROR_MORE_DATA, and <b>MsiGetProductInfo</b> contains the size of the string, in characters, without counting the NULL character.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetproductproperty"></a>MsiGetProductProperty</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetProductProperty</b> function retrieves product properties. These properties are in the product database.</p>
<pre><code><b>UINT MsiGetProductProperty(
</b>  <b>MSIHANDLE</b> <i>hProduct</i><b>, </b>  // product handle obtained from <b>MsiOpenProduct</b>
  <b>LPCTSTR</b> <i>szProperty</i><b>,  </b> // property name, case-sensitive
  <b>LPTSTR</b> <i>lpValueBuf</i><b>,</b>    // returned value, NULL if not desired
  <b>DWORD</b> <i>*pcchValueBuf</i>   // in/out buffer character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>hProduct</i></dt>
<dd>
Handle to the product obtained from <a href="msi_5f78.htm"><b>MsiOpenProduct</b></a>.</dd>
<dt>
<i>szProperty</i></dt>
<dd>
Specifies the property to retrieve. This is case-sensitive.</dd>
<dt>
<i>lpValueBuf</i></dt>
<dd>
Pointer to a buffer that receives the property value. The value is truncated and null-terminated if <i>lpValueBuf</i> is too small. This parameter can be NULL.</dd>
<dt>
<i>pcchValueBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpValueBuf</i> parameter. This size should include the terminating NULL character.
<p>
If <i>lpValueBuf</i> is NULL, <i>pcchValueBuf</i> can be NULL.

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_INVALID_HANDLE</dt>
<dd>
An invalid handle was passed to the function.</dd>
<dt>
ERROR_MORE_DATA</dt>
<dd>
A buffer is too small to hold the entire property value.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.
</dd>
</dl>
<h4>Remarks</h4>
<p>
When the <b>MsiGetProductProperty</b> function returns, the <i>pcchValueBuf</i> parameter contains the length of the class string stored in the buffer. The count returned does not include the terminating NULL character. If the buffer is not big enough, <b>MsiGetProductProperty</b> returns ERROR_MORE_DATA, and <b>MsiGetProductProperty</b> contains the size of the string, in characters, without counting the NULL character.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_product_query_functions">Product Query Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msigetuserinfo"></a>MsiGetUserInfo</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiGetUserInfo</b> function returns the registered user information for an installed product.</p>
<pre><code><b>USERINFOSTATE MsiGetUserInfo(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>      // product code
  <b>LPTSTR</b> <i>lpUserNameBuf</i><b>,</b>   // buffer to return user name
  <b>DWORD</b> <i>*pcchUserNameBuf</i><b>,</b> // in/out buffer character count,
                          // including NULL
  <b>LPTSTR</b> <i>lpOrgNameBuf</i><b>,</b>    // buffer to return organization name
  <b>DWORD</b> <i>*pcchOrgNameBuf</i><b>,</b>  // in/out buffer character count,
                          // including NULL
  <b>LPTSTR</b> <i>lpSerialBuf</i><b>,</b>     // buffer to return product ID
  <b>DWORD</b> <i>*pcchSerialBuf</i>    // in/out buffer character count,
                          // including NULL
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product to be queried.</dd>
<dt>
<i>lpUserNameBuf</i></dt>
<dd>
Pointer to a variable that receives the name of the user.</dd>
<dt>
<i>pcchUserNameBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpUserNameBuf</i> parameter. This size should include the terminating null character..</dd>
<dt>
<i>lpOrgNameBuf</i></dt>
<dd>
Pointer to a buffer that receives the organization name.</dd>
<dt>
<i>pcchOrgNameBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpOrgNameBuf</i> parameter. This size should include the terminating null character. </dd>
<dt>
<i>lpSerialBuf</i></dt>
<dd>
Pointer to a buffer that receives the product ID.</dd>
<dt>
<i>pcchSerialBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpSerialBuf</i> parameter. This size should include the terminating null character.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
USERINFOSTATE_ABSENT</dt>
<dd>
Some or all of the user information is absent.</dd>
<dt>
USERINFOSTATE_INVALIDARG</dt>
<dd>
One of the function parameters was invalid.</dd>
<dt>
USERINFOSTATE_MOREDATA</dt>
<dd>
A buffer is too small to hold the requested data.</dd>
<dt>
USERINFOSTATE_PRESENT</dt>
<dd>
The function completed successfully.</dd>
<dt>
USERINFOSTATE_UNKNOWN</dt>
<dd>
The product code does not identify a known product.
</dd>
</dl>
<h4>Remarks</h4>
<p>
When the <b>MsiGetUserInfo</b> function returns, the <i>pcchNameBuf</i> parameter contains the length of the class string stored in the buffer. The count returned does not include the terminating NULL character. If the buffer is not big enough, the <b>MsiGetUserInfo</b> function returns USERINFOSTATE_MOREDATA, and <b>MsiGetUserInfo</b> contains the size of the string, in characters, without counting the NULL character.</p>
<p>
The user information is considered to be present even in the absence of a company name.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiinstallmissingcomponent"></a>MsiInstallMissingComponent</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiInstallMissingComponent </b>function installs files that are unexpectedly missing.</p>
<pre><code><b>UINT MsiInstallMissingComponent(
</b>  <b>LPCTSTR </b><i>szProduct</i><b>,</b>           // product code
  <b>LPCTSTR</b> <i>szComponent</i><b>,</b><i> </i>        // component ID
<b>  INSTALLSTATE </b><i>eInstallState</i><b>   </b>// install type
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product that owns the component to be installed.</dd>
<dt>
<i>szComponent</i></dt>
<dd>
Identifies the component to be installed.</dd>
<dt>
<i>eInstallState</i></dt>
<dd>
Specifies the way the component should be installed. This parameter must be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=50%>Value</th>
<th align=left width=50%>Meaning</th>
</tr>
<tr valign=top>
<td width=50%>INSTALLSTATE_LOCAL</td>
<td width=50%>The component should be locally installed.</td>
</tr>
<tr valign=top>
<td width=50%>INSTALLSTATE_SOURCE</td>
<td width=50%>The component should be installed to run from the source.</td>
</tr>
<tr valign=top>
<td width=50%>INSTALLSTATE_DEFAULT</td>
<td width=50%>The component should be installed according to the installer defaults.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION </dt>
<dd>
The configuration information is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE </dt>
<dd>
The installation failed.</dd>
<dt>
ERROR_INSTALL_SOURCE_ABSENT </dt>
<dd>
The source was unavailable.</dd>
<dt>
ERROR_INSTALL_SUSPEND </dt>
<dd>
The installation was suspended.</dd>
<dt>
ERROR_INSTALL_USEREXIT </dt>
<dd>
The user exited the installation.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
One of the parameters is invalid.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT </dt>
<dd>
The product code is unrecognized.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiInstallMissingComponent</b> function resolves the feature(s) that the component belongs to. Then, the product feature that requires the least additional disk space is installed.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<p>&nbsp;</p>

<h1><a name="_msi_msiinstallmissingfile"></a>MsiInstallMissingFile</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiInstallMissingFile</b> function installs files that are unexpectedly missing.</p>
<pre><code><b>UINT MsiInstallMissingFile(
</b>  <b>LPCTSTR </b><i>szProduct</i><b>,</b>      // product code
  <b>LPCTSTR</b> <i>szFile </i>         // file name, without path
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product that owns the file to be installed.</dd>
<dt>
<i>szFile</i></dt>
<dd>
Identifies the file to be installed.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION </dt>
<dd>
The configuration information is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE </dt>
<dd>
The installation failed.</dd>
<dt>
ERROR_INSTALL_SOURCE_ABSENT </dt>
<dd>
The source was unavailable.</dd>
<dt>
ERROR_INSTALL_SUSPEND </dt>
<dd>
The installation was suspended.</dd>
<dt>
ERROR_INSTALL_USEREXIT </dt>
<dd>
The user exited the installation.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
A parameter was invalid.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT </dt>
<dd>
The product code is unrecognized.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiInstallMissingFile</b> function obtains the component that the file belongs to from the file table. Then, the product feature that requires the least additional disk space is installed.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiinstallproduct"></a>MsiInstallProduct</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiInstallProduct</b> function installs or uninstalls a product.</p>
<pre><code><b>UINT MsiInstallProduct(
</b>  <b>LPCTSTR</b> <i>szPackagePath</i><b>,</b>    // path to package
  <b>LPCTSTR</b> <i>szCommandLine  </i>   // package command line
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szPackagePath</i></dt>
<dd>
Specifies the path to the package.</dd>
<dt>
<i>szCommandLine</i></dt>
<dd>
Specifies the command line property settings. This should be a list of the format <i>Property=Setting Property=Setting.</i>
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiInstallProduct</b> function displays the user interface with the current settings and log mode. You can change user interface settings with the <a href="msi_2j3d.htm"><b>MsiSetInternalUI</b></a> and <a href="msi_5dm1.htm"><b>MsiSetExternalUI</b></a> functions. You can set the log mode with the <a href="msi_2ch3.htm"><b>MsiEnableLog</b></a> function.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msilocatecomponent"></a>MsiLocateComponent</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiLocateComponent</b> function returns the full path to an installed component without a product code. This function attempts to determine the product using <a href="msi_59ph.htm"><b>MsiGetProductCode</b></a>, but is not guaranteed to find the correct product for the caller. <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a> should always be called when possible.</p>
<pre><code><b>INSTALLSTATE MsiLocateComponent(
  LPCTSTR</b> <i>szComponent</i><b>,</b>  // component Id, string GUID
<b>  LPTSTR</b> <i>lpPathBuf</i><b>,</b>     // returned path
<b>  DWORD</b> <i>*pcchBuf</i>        // in/out buffer character count
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies the component ID of the component to be located.</dd>
<dt>
<i>lpPathBuf</i></dt>
<dd>
Pointer to a variable that receives the path to the component. This parameter can be NULL.</dd>
<dt>
<i>pcchBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpPathBuf</i> parameter. 
<p>
If <i>lpPathBuf</i> is NULL, <i>pcchBuf</i> can be NULL. 

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INSTALL_NOTUSED</dt>
<dd>
The component being requested is disabled on the computer.</dd>
<dt>
INSTALLSTATE_ABSENT</dt>
<dd>
The component is not installed.</dd>
<dt>
INSTALLSTATE_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
INSTALLSTATE_INVALIDARG</dt>
<dd>
One of the function parameters is invalid.</dd>
<dt>
INSTALLSTATE_LOCAL</dt>
<dd>
The component is installed locally.</dd>
<dt>
INSTALLSTATE_SOURCE</dt>
<dd>
The component is installed to run from source.</dd>
<dt>
INSTALLSTATE_SOURCEABSENT</dt>
<dd>
The component source is inaccessible.</dd>
<dt>
INSTALLSTATE_UNKNOWN</dt>
<dd>
The product code or component ID is unknown.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Upon success of the <b>MsiLocateComponent</b> function, the <i>pcchBuf</i> parameter contains the length of the string in <i>lpPathBuf</i>.</p>
<p>
The <b>MsiLocateComponent</b> function might return INSTALLSTATE_ABSENT or INSTALL_STATE_UNKNOWN, for the following reasons:
<ul>
<li>
INSTALLSTATE_ABSENT<p>
The application did not properly ensure that the feature was installed by calling <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a> and, if necessary, <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a>. 
</li>
<li>
INSTALLSTATE_UNKNOWN <p>
The feature is not published. The application should have determined this earlier by calling <a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a> or <a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a>.<b> </b>The application makes these calls while it initializes. An application should only use features that are known to be published. Since INSTALLSTATE_UNKNOWN should have been returned by <b>MsiUseFeature</b> as well, either <b>MsiUseFeature</b> was not called, or its return value was not properly checked.
</li>
</ul>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_component_specific_functions">Component-Specific Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiopenpackage"></a>MsiOpenPackage</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiOpenPackage</b> function opens a package for use with the functions that access the product database. The <a href="msi_6g6d.htm"><b>MsiCloseHandle</b></a> function must be called with the handle when the handle is no longer needed.</p>
<pre><code><b>UINT MsiOpenPackage(
</b>  <b>LPCTSTR</b> <i>szPackagePath</i><b>,</b>  // the full path to the package
  <b>MSIHANDLE</b> <i>*hProduct</i>     // returned product handle, must be closed
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szPackagePath</i></dt>
<dd>
Specifies the path to the package.</dd>
<dt>
<i>hProduct</i></dt>
<dd>
Pointer to a variable that receives the product handle.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration information is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The product could not be opened.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.
</dd>
</dl>
<h4>Remarks</h4>
<p>
MsiOpenPackage can accept an opened database handle in the form "#nnnn", where nnnn is the database handle in string form, i.e. #123, in lieu of a path to the package. This is intended for development tasks such as running validation actions, or for use with database management tools.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_product_query_functions">Product Query Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiopenproduct"></a>MsiOpenProduct</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiOpenProduct</b> function opens a product for use with the functions that access the product database. The <a href="msi_6g6d.htm"><b>MsiCloseHandle</b></a> function must be called with the handle when the handle is no longer needed.</p>
<pre><code><b>UINT MsiOpenProduct(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>   // product code
  <b>MSIHANDLE</b> <i>*hProduct</i>  // returned product handle, must be closed
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code of the product to be opened.</dd>
<dt>
<i>hProduct</i></dt>
<dd>
Pointer to a variable that receives the product handle.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration information is corrupt.</dd>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The product could not be opened.</dd>
<dt>
ERROR_INSTALL_SOURCE_ABSENT </dt>
<dd>
The source was unavailable.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The product code was unrecognized.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_product_query_functions">Product Query Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiprovidecomponent"></a>MsiProvideComponent</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiProvideComponent</b> function returns the full component path, performing any necessary installation. This function prompts for source if necessary and increments the usage count for the feature.</p>
<pre><code><b>UINT MsiProvideComponent(
</b>  <b>LPCTSTR</b> <i>szProduct</i>,    // product code in case install required
  <b>LPCTSTR</b> <i>szFeature</i><b>,</b>    // feature ID in case install required
  <b>LPCTSTR</b> <i>szComponent</i><b>,</b>  // component ID
  <b>DWORD</b><i> dwInstallMode,</i>  // the install mode
  <b>LPTSTR</b> <i>lpPathBuf</i><b>,</b>     // returned path to component key file
  <b>DWORD</b> <i>*pcchPathBuf</i>    // in/out buffer character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product that contains the feature with the necessary component.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Specifies the feature ID of the feature with the necessary component.</dd>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies the component code of the necessary component.</dd>
<dt>
<i>dwInstallMode</i></dt>
<dd>
Defines the installation mode. This parameter can be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=47%>Value</th>
<th align=left width=53%>Meaning</th>
</tr>
<tr valign=top>
<td width=47%>INSTALLMODE_DEFAULT</td>
<td width=53%>Provide the component, performing any installation, if necessary.</td>
</tr>
<tr valign=top>
<td width=47%>INSTALLMODE_EXISTING</td>
<td width=53%>Provide the component only if the feature exists, else return ERROR_FILE_NOT_FOUND.</td>
</tr>
<tr valign=top>
<td width=47%>combination of the REINSTALLMODE flags</td>
<td width=53%>Call <a href="msi_4ag5.htm"><b>MsiReinstallFeature</b></a> to reinstall feature using this parameter for the <i>dwReinstallMode</i> parameter, and then provide the component.</td>
</tr>
</table><br>

</dd>
<dt>
<i>lpPathBuf</i></dt>
<dd>
Pointer to a variable that receives the path to the component. This parameter can be NULL.</dd>
<dt>
<i>pcchPathBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpPathBuf</i> parameter. 
<p>
If <i>lpPathBuf</i> is NULL, <i>pcchBuf</i> can be NULL.  

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
ERROR_FILE_NOT_FOUND</dt>
<dd>
The feature is absent or broken. this error is returned for dwInstallMode = INSTALLMODE_EXISTING.</dd>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The installation failed.</dd>
<dt>
ERROR_INSTALL_NOTUSED</dt>
<dd>
The component being requested is disabled on the computer.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_INSTALL_SERVICE_FAILURE</dt>
<dd>
The installation service could not be accessed.</dd>
<dt>
ERROR_INSTALL_SUSPEND</dt>
<dd>
The installation was suspended and is incomplete.</dd>
<dt>
ERROR_INSTALL_USEREXIT</dt>
<dd>
The user canceled the installation.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_FEATURE</dt>
<dd>
The feature ID does not identify a known feature.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The product code does not identify a known product.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Upon success of the <b>MsiProvideComponent</b> function, the <i>pcchPathBuf</i> parameter contains the length of the string in <i>lpPathBuf</i>.</p>
<p>
The <b>MsiProvideComponent</b> function combines the functionality of <a href="msi_3ckl.htm"><b>MsiUseFeature</b></a>, <a href="msi_8cit.htm"><b>MsiConfigureFeature</b></a>, and <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a>. You can use the <b>MsiProvideComponent</b> function to simplify the calling sequence. However, because this function increments the usage count, use it with caution to prevent inaccurate usage counts. The <b>MsiProvideComponent</b> function also provides less flexibility than the series of individual calls. </p>
<p>
If the application is recovering from an unexpected situation, the application has probably already called <b>MsiUseFeature</b> and incremented the usage count. In this case, the application should call <b>MsiConfigureFeature</b> instead of <b>MsiProvideComponent</b> to avoid incrementing the count again.</p>
<p>
The INSTALLMODE_EXISTING option cannot be used in combination with the REINSTALLMODE flag</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_component_specific_functions">Component-Specific Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiprovidequalifiedcomponent"></a>MsiProvideQualifiedComponent</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiProvideQualifiedComponent </b>function returns the full component path for a qualified component and performs any necessary installation. This function prompts for source if necessary and increments the usage count for the feature.</p>
<pre><code><b>UINT MsiProvideQualifiedComponent(
</b>  <b>LPCTSTR</b> <i>szComponent</i><b>,</b>  // component ID
  <b>LPCTSTR</b> <i>szQualifier</i><b>,</b>  // specifies which component to access
  <b>DWORD</b><i> dwInstallMode,</i>  // the install mode
  <b>LPTSTR</b> <i>lpPathBuf</i><b>, </b>    // in/out returned path, NULL if not needed
  <b>DWORD</b> <i>*pcchPathBuf</i>    // in/out buffer character count
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szComponent</i></dt>
<dd>
Specifies the component ID that for the requested component. This may not be the GUID for the component itself but rather a server that provides the correct functionality, as in the ComponentID column of the <a href="tref_7xt1.htm">PublishComponent table</a>.</dd>
<dt>
<i>szQualifier</i></dt>
<dd>
Specifies a qualifier into a list of advertising components (from <a href="tref_7xt1.htm">PublishComponent Table</a>).</dd>
<dt>
<i>dwInstallMode</i></dt>
<dd>
Defines the installation mode. This parameter can be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=47%>Value</th>
<th align=left width=53%>Meaning</th>
</tr>
<tr valign=top>
<td width=47%>INSTALLMODE_DEFAULT</td>
<td width=53%>Provide the component, performing any installation, if necessary.</td>
</tr>
<tr valign=top>
<td width=47%>INSTALLMODE_EXISTING</td>
<td width=53%>Provide the component only if the feature exists, else return ERROR_FILE_NOT_FOUND.</td>
</tr>
<tr valign=top>
<td width=47%>combination of the REINSTALLMODE flags</td>
<td width=53%>Call <a href="msi_4ag5.htm"><b>MsiReinstallFeature</b></a> to reinstall feature using this parameter for the <i>dwReinstallMode</i> parameter, and then provide the component.</td>
</tr>
</table><br>

</dd>
<dt>
<i>lpPathBuf</i></dt>
<dd>
Pointer to a variable that receives the path to the component. This parameter can be NULL.</dd>
<dt>
<i>pcchPathBuf</i></dt>
<dd>
Pointer to a variable that specifies the size, in characters, of the buffer pointed to by the <i>lpPathBuf</i> parameter. 
<p>
If <i>lpPathBuf</i> is NULL, <i>pcchBuf</i> can be NULL. 

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INDEX_ABSENT</dt>
<dd>
Component qualifier not present.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_FILE_NOT_FOUND</dt>
<dd>
The feature is absent or broken. this error is returned for dwInstallMode = INSTALLMODE_EXISTING.</dd>
<dt>
ERROR_UNKNOWN_COMPONENT</dt>
<dd>
The specified component is unknown.</dd>
<dt>
Any <a href="msi_4rxv.htm">Action Error</a></dt>
<dd>
An error relating to an action occurred.</dd>
<dt>
Any <a href="msi_5svn.htm">Initialization Error</a></dt>
<dd>
An error relating to initialization occurred.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Upon success of the <b>MsiProvideQualifiedComponent</b> function, the <i>pcchPathBuf</i> parameter contains the length of the string in <i>lpPathBuf</i>.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_component_specific_functions">Component-Specific Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiqueryfeaturestate"></a>MsiQueryFeatureState</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiQueryFeatureState</b> function returns the installed state for a product feature.</p>
<pre><code><b>INSTALLSTATE MsiQueryFeatureState(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>    // product code
  <b>LPCTSTR</b> <i>szFeature</i>     // feature ID
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product that contains the feature of interest.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Identifies the feature of interest.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
INSTALLSTATE_ABSENT</dt>
<dd>
The feature is not installed.</dd>
<dt>
INSTALLSTATE_ADVERTISED</dt>
<dd>
The feature is advertised</dd>
<dt>
INSTALLSTATE_LOCAL</dt>
<dd>
The feature is installed locally.</dd>
<dt>
INSTALLSTATE_SOURCE</dt>
<dd>
The feature is installed to run from source.</dd>
<dt>
INSTALLSTATE_INVALIDARG</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
INSTALLSTATE_UNKNOWN</dt>
<dd>
The product code or feature ID is unknown.</dd>
<dt>
INSTALLSTATE_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiQueryFeatureState</b> function does not validate that the feature is actually accessible.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiqueryproductstate"></a>MsiQueryProductState</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiQueryProductState</b> function returns the installed state for a product.</p>
<pre><code><b>INSTALLSTATE MsiQueryProductState(
</b>  <b>LPCTSTR</b> <i>szProduct</i>  // product code
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code that identifies the product to be queried.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
INSTALLSTATE_ABSENT </dt>
<dd>
The product is not installed.</dd>
<dt>
INSTALLSTATE_BAD_CONFIGURATION</dt>
<dd>
The configuration data is corrupt.</dd>
<dt>
INSTALLSTATE_DEFAULT </dt>
<dd>
The product is installed. </dd>
<dt>
INSTALLSTATE_INVALIDARG</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
INSTALLSTATE_UNKNOWN</dt>
<dd>
The product code does not identify a known product.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_system_status_functions">System Status Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msireinstallfeature"></a>MsiReinstallFeature</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiReinstallFeature</b> function validates or corrects problems with features.</p>
<pre><code><b>UINT MsiReinstallFeature(
</b>  <b>LPCTSTR</b> <i>szProduct</i>,       // product code
  <b>LPCTSTR</b> <i>szFeature</i>,       // feature ID
  <b>LPCTSTR</b> <i>dwReinstallMode</i>  // one or more REINSTALLMODE modes
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product containing the feature to be reinstalled.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Identifies the feature to be reinstalled. </dd>
<dt>
<i>dwReinstallMode</i></dt>
<dd>
Specifies what to install. This parameter can be one or more of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=63%>Value</th>
<th align=left width=37%>Meaning</th>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_REPAIR</td>
<td width=37%>Repair any defects encountered.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEMISSING</td>
<td width=37%>Reinstall only if the file is missing.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEOLDERVERSION</td>
<td width=37%>Reinstall if the file is missing or is an older version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEEQUALVERSION</td>
<td width=37%>Reinstall if the file is missing or is an equal or older version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEEXACT</td>
<td width=37%>Reinstall if the file is missing or is not an exact version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEVERIFY</td>
<td width=37%>Check sum executables, and reinstall if they are missing or corrupt.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEREPLACE</td>
<td width=37%>Reinstall all files regardless of version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_USERDATA</td>
<td width=37%>Insure required user regular entries.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_MACHINEDATA</td>
<td width=37%>Insure required machine regular entries.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_SHORTCUT</td>
<td width=37%>Validate shortcuts and progman items.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The installation failed.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_INSTALL_SERVICE_FAILURE</dt>
<dd>
The installation service could not be accessed.</dd>
<dt>
ERROR_INSTALL_SUSPEND</dt>
<dd>
The installation was suspended and is incomplete.</dd>
<dt>
ERROR_INSTALL_USEREXIT</dt>
<dd>
The user canceled the installation.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_FEATURE</dt>
<dd>
The feature ID does not identify a known feature.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The product code does not identify a known product.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiReinstallFeature</b> function can also verify registry entries and shortcuts. </p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msireinstallproduct"></a>MsiReinstallProduct</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiReinstallProduct</b> function validates or corrects installation problems in products.</p>
<pre><code><b>INSTALLSTATE MsiReinstallProduct(
</b>  <b>LPCTSTR</b> <i>szProduct</i><b>,</b>        // product code
  <b>DWORD</b> <i>dwReinstallMode</i>     // one or more REINSTALLMODE modes
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product to be reinstalled.</dd>
<dt>
<i>dwReinstallMode</i></dt>
<dd>
Specifies the reinstall mode. This parameter can be one or more of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=63%>Value</th>
<th align=left width=37%>Meaning</th>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_REPAIR</td>
<td width=37%>Repair any defects encountered.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEMISSING</td>
<td width=37%>Reinstall only if the file is missing.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEOLDERVERSION</td>
<td width=37%>Reinstall if the file is missing or is an older version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEEQUALVERSION</td>
<td width=37%>Reinstall if the file is missing or is an equal or older version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEEXACT</td>
<td width=37%>Reinstall if the file is missing or is not an exact version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEVERIFY</td>
<td width=37%>Check sum executables, and reinstall if they are missing or corrupt.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_FILEREPLACE</td>
<td width=37%>Reinstall all the files regardless of version.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_USERDATA</td>
<td width=37%>Insure required user regular entries.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_MACHINEDATA</td>
<td width=37%>Insure required machine regular entries.</td>
</tr>
<tr valign=top>
<td width=63%>REINSTALLMODE_SHORTCUT</td>
<td width=37%>Validate shortcuts and progman items.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INSTALL_FAILURE</dt>
<dd>
The installation failed.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
An invalid parameter was passed to the function.</dd>
<dt>
ERROR_INSTALL_SERVICE_FAILURE</dt>
<dd>
The installation service could not be accessed.</dd>
<dt>
ERROR_INSTALL_SUSPEND</dt>
<dd>
The installation was suspended and is incomplete.</dd>
<dt>
ERROR_INSTALL_USEREXIT</dt>
<dd>
The user canceled the installation.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The function completed successfully.</dd>
<dt>
ERROR_UNKNOWN_PRODUCT</dt>
<dd>
The product code does not identify a known product.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiReinstallProduct</b> function typically validates or corrects installations.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_installation_and_configuration_functions">Installation and Configuration Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msisetexternalui"></a>MsiSetExternalUI</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiSetExternalUI</b> function enables an external user-interface handler. This user interface is then used for all subsequent calls to user-interface-generating installer functions in this process.</p>
<pre><code><b>INSTALLUI_HANDLER MsiSetExternalUI(
</b>  <b>INSTALLUI_HANDLER</b> <i>puiHandler</i><b>,</b> // UI handler
  <b>DWORD</b> <i>dwMessageFilter</i>,        // bit flags designating which messages to handle
  <b>LPVOID</b> <i>pvContext</i>              // application context
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>puiHandler</i></dt>
<dd>
Specifies a callback function that conforms to the <a href="msi_2g4y.htm"><b>INSTALLUI_HANDLER</b></a> specification.</dd>
<dt>
<i>dwMessageFilter</i></dt>
<dd>
Specifies which messages to handle.</dd>
<dt>
<i>pvContext</i></dt>
<dd>
Pointer to an application context. This context is returned to the application through the user-interface handler.
</dd>
</dl>
<h4>Return Values</h4>
<p>
The return value is the previously set external handler, or 0 if there was no previously set handler. </p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_user_interface_and_logging_functions">Interface and Logging Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msisetinternalui"></a>MsiSetInternalUI</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiSetInternalUI</b> function enables the installer's internal user interface. This user interface is then used for all subsequent calls to user-interface-generating installer functions in this process.</p>
<pre><code><b>INSTALLUILEVEL MsiSetInternalUI(
</b>  <b>INSTALLUILEVEL</b> <i>dwUILevel</i><b>,</b>  // UI level
  <b>HWND</b> <i>*phWnd</i>                // handle of owner window
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>dwUILevel</i></dt>
<dd>
Specifies the level of complexity of the user interface. This parameter can be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=51%>Value</th>
<th align=left width=49%>Meaning</th>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_FULL</td>
<td width=49%>Authored user interface with wizards, progress, and errors.</td>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_REDUCED</td>
<td width=49%>Authored user interface with wizard dialog boxes suppressed.</td>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_BASIC</td>
<td width=49%>Simple progress and error handling.</td>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_DEFAULT</td>
<td width=49%>The installer chooses an appropriate user interface level.</td>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_NOCHANGE</td>
<td width=49%>The installation level is not changed.</td>
</tr>
<tr valign=top>
<td width=51%>INSTALLUILEVEL_NONE</td>
<td width=49%>Completely silent installation.</td>
</tr>
</table><br>

</dd>
<dt>
<i>phWnd</i></dt>
<dd>
Pointer to a window. This window becomes the owner of any user interface created. A pointer to the previous owner of the user interface is returned. If this parameter is NULL, the owner of the user interface does not change.
</dd>
</dl>
<h4>Return Values</h4>
<p>
The previous user interface level is returned. If an invalid <i>dwUILevel</i> is passed, then INSTALLUILEVEL_NOCHANGE<i> </i>is returned.</p>
<h4>Remarks</h4>
<p>
The <b>MsiSetInternalUI</b> function is useful when the installer must display a user interface. For example, if a feature is installed, but the source is a compact disc that must be inserted, the installer prompts the user for the compact disc. Depending on the nature of the installation, the application might also display progress indicators or query the user for information. </p>
<p>
When Msi.dll is loaded, the user interface level is set to DEFAULT and the user interface owner is set to 0 (that is, the initial user interface owner is the desktop).</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_user_interface_and_logging_functions">Interface and Logging Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiusefeature"></a>MsiUseFeature</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiUseFeature</b> function increments the usage count for a particular feature and indicates the installation state for that feature. This function should be used to indicate an application's intent to use a feature.</p>
<pre><code><b>INSTALLSTATE MsiUseFeature(
  LPCTSTR </b><i>szProduct</i><b>,</b><i>   </i>// product that owns the feature
<b>  LPCTSTR </b><i>szFeature    </i>// feature to be used
<b>);</b>
 </code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szProduct</i></dt>
<dd>
Specifies the product code for the product that owns the feature to be used.</dd>
<dt>
<i>szFeature</i></dt>
<dd>
Identifies the feature to be used.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
INSTALLSTATE_ABSENT</dt>
<dd>
The feature is not installed.</dd>
<dt>
INSTALLSTATE_ADVERTISED</dt>
<dd>
The feature is advertised</dd>
<dt>
INSTALLSTATE_LOCAL</dt>
<dd>
The feature is locally installed and available for use.</dd>
<dt>
INSTALLSTATE_SOURCE</dt>
<dd>
The feature is installed from the source and available for use.</dd>
<dt>
INSTALLSTATE_UNKNOWN</dt>
<dd>
The feature is not published.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The <b>MsiUseFeature</b> function should only be used on features known to be published. INSTALLSTATE_UNKNOWN indicates that the program is trying to use a feature that is not published. The application should determine whether the feature is published before calling <b>MsiUseFeature</b> by calling <a href="msi_4e3p.htm"><b>MsiQueryFeatureState</b></a> or <a href="msi_0e9f.htm"><b>MsiEnumFeatures</b></a>. The application should make these calls while it initializes. An application should only use features that are known to be published.</p>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<h4>See Also</h4>
<p>
<a href="msi_8vqd.htm#_msi_application_only_functions">Application-Only Functions</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_msiverifypackage"></a>MsiVerifyPackage</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>MsiVerifyPackage</b> function verifies that the given file is an installation package.</p>
<pre><code><b>UINT MsiVerifyPackage(
</b>  <b>LPCTSTR</b> <i>szPackagePath</i>  // location of package
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>szPackagePath</i></dt>
<dd>
Specifies the path and file name of the package.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
ERROR_INSTALL_PACKAGE_INVALID</dt>
<dd>
The file is not a valid package.</dd>
<dt>
ERROR_INSTALL_PACKAGE_OPEN_FAILED</dt>
<dd>
The file could not be opened.</dd>
<dt>
ERROR_INVALID_PARAMETER</dt>
<dd>
The parameter is not valid.</dd>
<dt>
ERROR_SUCCESS</dt>
<dd>
The file is a package.
</dd>
</dl>
<h4>QuickInfo</h4>
<p>
<b>&nbsp;&nbsp;Windows NT: </b>Requires version 4.0 or later. Available as a redistributable for Windows NT 4.0.<br>
<b>&nbsp;&nbsp;Windows: </b>Requires Windows 95 or later. Available as a redistributable for Windows 95.<br>
<b>&nbsp;&nbsp;Windows CE: </b>Unsupported.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in msi.h.<br>
<b>&nbsp;&nbsp;Import Library: </b>Use msi.lib.<br>
<b>&nbsp;&nbsp;Unicode: </b>Implemented as Unicode and ANSI versions on Windows NT.</p>
<p>&nbsp;</p>

<h1><a name="_msi_initialization_errors"></a>Initialization Errors</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=71%>Error Code</th>
<th align=left width=29%>Error</th>
</tr>
<tr valign=top>
<td width=71%>ERROR_SUCCESS</td>
<td width=29%>initialization complete</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_ALREADY_INITIALIZED</td>
<td width=29%>this engine object is already initialized</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INVALID_COMMAND_LINE</td>
<td width=29%>invalid command line syntax</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_ALREADY_RUNNING</td>
<td width=29%>an installation is already in progress</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_PACKAGE_OPEN_FAILED</td>
<td width=29%>database could not be opened</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_PACKAGE_INVALID</td>
<td width=29%>incompatible database</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_PACKAGE_VERSION</td>
<td width=29%>installer version does not support database format</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_PLATFORM_UNSUPPORTED</td>
<td width=29%>the platform specified by the  <a href="sref_80hl.htm">Template Summary property</a> is not supported.</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_SERVICE_FAILURE_FAILURE</td>
<td width=29%>install server could not be accessed</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_BAD_CONFIGURATION</td>
<td width=29%>configuration data is corrupt</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_UI_FAILURE</td>
<td width=29%>could not initialize handler interface</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_LOG_FAILURE</td>
<td width=29%>could not open log file in requested mode</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_LANGUAGE_UNSUPPORTED</td>
<td width=29%>no acceptable language could be found</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_TRANSFORM_FAILURE</td>
<td width=29%>database transform failed to merge</td>
</tr>
<tr valign=top>
<td width=71%>ERROR_INSTALL_PACKAGE_REJECTED</td>
<td width=29%>digital signature rejected</td>
</tr>
</table><br>
<p>&nbsp;</p>

<h1><a name="_msi_action_errors"></a>Action Errors</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=58%>Error Code</th>
<th align=left width=42%>Error</th>
</tr>
<tr valign=top>
<td width=58%>ERROR_INVALID_PARAMETER</td>
<td width=42%>One of the parameters was invalid</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_SUCCESS </td>
<td width=42%>Action completed successfully</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_UNKNOWN_PRODUCT </td>
<td width=42%>Product code is unrecognized</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_INSTALL_FAILURE </td>
<td width=42%>Install failed</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_BAD_CONFIGURATION </td>
<td width=42%>Corrupt configuration information</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_INSTALL_SOURCE_ABSENT </td>
<td width=42%>The source was unavailable</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_INSTALL_SUSPEND </td>
<td width=42%>The install was suspended</td>
</tr>
<tr valign=top>
<td width=58%>ERROR_INSTALL_USEREXIT </td>
<td width=42%>The user exited the install</td>
</tr>
</table><br>
<p>&nbsp;</p>

<h1><a name="_msi_installui_handler"></a>INSTALLUI_HANDLER</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <b>INSTALLUI_HANDLER</b> function prototype defines a callback function that the Installer Service calls for progress notification and error messages.</p>
<pre><code><b>INT(WINAPI*INSTALLUI_HANDLER)(
</b>  <b>LPVOID</b> <i>pvContext</i><b>,</b>   // application context
  <b>UINT</b> <i>iMessageType</i><b>,</b>  // message type
  <b>LPCTSTR</b> <i>szMessage</i>   // message
<b>);</b>
<b> </b></code></pre>
<h4>Parameters</h4>
<dl>
<dt>
<i>pvContext</i></dt>
<dd>
Enables the application to determine its context when it is called back.</dd>
<dt>
<i>iMessageType</i></dt>
<dd>
Specifies a combination of one message box style, one message box icon type, one default button, and one installation message type. This parameter must be one of the following.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Message Box StylesFlag</th>
<th align=left width=56%>Meaning</th>
</tr>
<tr valign=top>
<td width=44%>MB_ABORTRETRYIGNORE</td>
<td width=56%>The message box contains the <b>Abort</b>, <b>Retry</b>, and <b>Ignore</b> buttons.</td>
</tr>
<tr valign=top>
<td width=44%>MB_OK</td>
<td width=56%>The message box contains the <b>OK</b> button. This is the default.</td>
</tr>
<tr valign=top>
<td width=44%>MB_OKCANCEL</td>
<td width=56%>The message box contains the <b>OK</b> and <b>Cancel</b> buttons.</td>
</tr>
<tr valign=top>
<td width=44%>MB_RETRYCANCEL</td>
<td width=56%>The message box contains the <b>Retry</b> and <b>Cancel</b> buttons.</td>
</tr>
<tr valign=top>
<td width=44%>MB_YESNO</td>
<td width=56%>The message box contains the <b>Yes</b> and <b>No</b> buttons.</td>
</tr>
<tr valign=top>
<td width=44%>MB_YESNOCANCEL</td>
<td width=56%>The message box contains the <b>Yes</b>, <b>No</b>, and <b>Cancel</b> buttons.</td>
</tr>
</table><br>


<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Message Box IconTypesFlag</th>
<th align=left width=56%>Meaning</th>
</tr>
<tr valign=top>
<td width=44%>MB_ICONEXCLAMATION, MB_ICONWARNING</td>
<td width=56%>An exclamation point appears in the message box.</td>
</tr>
<tr valign=top>
<td width=44%>MB_ICONINFORMATION, MB_ICONASTERISK</td>
<td width=56%>The information sign appears in the message box.</td>
</tr>
<tr valign=top>
<td width=44%>MB_ICONQUESTION</td>
<td width=56%>A question mark appears in the message box.</td>
</tr>
<tr valign=top>
<td width=44%>MB_ICONSTOP, MB_ICONERROR, MB_ICONHAND</td>
<td width=56%>A stop sign appears in the message box.</td>
</tr>
</table><br>


<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Default ButtonsFlag</th>
<th align=left width=56%>Meaning</th>
</tr>
<tr valign=top>
<td width=44%>MB_DEFBUTTON1</td>
<td width=56%>The first button is the default button.</td>
</tr>
<tr valign=top>
<td width=44%>MB_DEFBUTTON2</td>
<td width=56%>The second button is the default button.</td>
</tr>
<tr valign=top>
<td width=44%>MB_DEFBUTTON3</td>
<td width=56%>The third button is the default button.</td>
</tr>
<tr valign=top>
<td width=44%>MB_DEFBUTTON4</td>
<td width=56%>The fourth button is the default button.</td>
</tr>
</table><br>


<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=54%>Install Message TypesFlag</th>
<th align=left width=46%>Meaning</th>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_OUTOFMEMORY</td>
<td width=46%>Out-of-memory message</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_ERROR</td>
<td width=46%>Formatted error message</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_WARNING</td>
<td width=46%>Formatted warning message</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_USER</td>
<td width=46%>User request message.</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_INFO</td>
<td width=46%>Informative message for log</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_DIAGNOSTIC</td>
<td width=46%>Debug notification. This message displays if there is no log.</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_COMMONDATA</td>
<td width=46%>Dialog information for UI.  Type of data is specified in the first field, parameters follow in remaining fields. Fields are separated by colons. Types of COMMONDATA messages are:<p>
1:<i>LanguageID</i></p>
<p>
2:<i>Dialog Caption</i></p>
<p>
3:<i>Boolean, 1 to show cancel button, 0 to hide</i></p>
</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_ACTIONSTART</td>
<td width=46%>Start of action message. This message includes the action name and description.</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_ACTIONDATA</td>
<td width=46%>Formatted data associated with the individual action item.</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_PROGRESS</td>
<td width=46%>Progress gauge information. This message includes information on units so far and total number of units.</td>
</tr>
<tr valign=top>
<td width=54%>INSTALLMESSAGE_ACTIONDONE</td>
<td width=46%>End of action sequence. Indicates an exit-modeless dialog box.</td>
</tr>
</table><br>


<p>
The following defaults should be used if any of the preceding messages are missing: MB_OK, no icon, and MB_DEFBUTTON1. There is no default installation message type; a message type is always specified.
</dd>
<dt>
<i>szMessage</i></dt>
<dd>
Specifies the message text.
</dd>
</dl>
<h4>Return Values</h4>
<dl>
<dt>
-1</dt>
<dd>
An error was found in the message handler.</dd>
<dt>
0</dt>
<dd>
No action was taken.
</dd>
</dl>
<p>
The following return values map to the buttons specified by the message box style.</p>
<p>
IDOK<br>
IDCANCEL<br>
IDABORT<br>
IDRETRY<br>
IDIGNORE<br>
IDYES<br>
IDNO</p>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_roadmap_to_installer_database_documentation"></a>Roadmap to Installer Database Documentation</h1>
<p>
The Microsoft<font face="Symbol"> </font> Windows  installer database documentation contains overview and reference material for developers who want to write tools that create or modify installer packages. Complete installer packages are then adopted by application developers as means to manage the installation of their applications. Some of the general information in this section is also useful for application developers and administrators who want to modify existing installer packages and installation processes by using custom actions. To help you find the information you need, the following list shows the main sections in the installer database documentation:
<ul>
<li>
<a href="novr_83kx.htm">Installer Database Schema</a></li>
<li>
<a href="qovr_07qr.htm">Database Access</a></li>
<li>
<a href="hand_0alh.htm">User Interface</a></li>
<li>
<a href="acts_4lmb.htm">Standard Actions</a></li>
<li>
<a href="prop_1xyr.htm">Properties</a></li>
<li>
<a href="sovr_99yl.htm">Summary Information Stream</a></li>
<li>
<a href="auto_8uqt.htm">Automation Interface</a></li>
<li>
<a href="dglo_5yih.htm">Glossary</a></li>
<li>
<a href="app_47g8.htm">Appendix</a></li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_installer_database_schema"></a>Installer Database Schema</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The material in this section is primarily for developers who want to write tools that create new installer packages and who therefore need detailed information about the installer's relational database. Complete installer packages are adopted by application developers as an efficient means to manage the installation of their applications. Some knowledge of the installation database is also useful to application developers and administrators who want to modify existing installer packages and installation processes using custom actions. For general information on the installer and component management technology, see <a href="over_2fjm.htm">About Windows Installer</a>.</p>
<p>
The installer database contains all the necessary information for the installation of an application. Therefore developers of tools for the creation of install packages, and developers creating install packages without using such tools, will need to understand the installer database. The following topics cover the major areas of functionality of the installer database:</p>
<p>
<a href="novr_5s4l.htm">About the Installer Database</a></p>
<p>
<a href="novr_1605.htm">Using the Installer Database</a></p>
<p>
<a href="tref_33j9.htm">Installer Database Reference</a></p>
<p>&nbsp;</p>

<h1><a name="_msi_about_the_installer_database"></a>About the Installer Database</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The installer database consists of many inter-related tables that together comprise a relational database of the information necessary to install a group of applications. Because the database is relational, changes made to one table get propagated automatically throughout the database. This is a very efficient process for introducing consistent changes into the installation process and means that users can more easily customize a large application or group of applications. The database tables therefore reflect the general layout of the entire group of applications, including:
<ul>
<li>
Available features</li>
<li>
Components</li>
<li>
Relationship between features and components</li>
<li>
Necessary registry settings</li>
<li>
User interface for the application</li>
</ul>
<p>
To create an installation database, you must populate the tables with all the information about the applications and the installation process. Manually authoring all these tables becomes a large task even for a moderate size installation, therefore some third-party tools are available to assist with building the installer database. It is helpful for understanding the scheme of the installer database to break it up into groups of related tables. The following sections describe groups of related tables.</p>
<p>
<a href="novr_29f4.htm">Core Tables Group</a></p>
<p>
<a href="novr_3gz4.htm">File Tables Group</a></p>
<p>
<a href="novr_4300.htm">Registry Tables Group</a></p>
<p>
<a href="novr_8lv4.htm">System Tables Group</a></p>
<p>
<a href="novr_3ovk.htm">Locator Tables Group</a></p>
<p>
<a href="novr_90z4.htm">Program Information Tables Group</a></p>
<p>
<a href="novr_6zao.htm">Installation Procedure Tables Group</a></p>
<p>
For a complete list of all tables in an installation database, see <a href="tref_07n7.htm">Installation Database Tables</a>.</p>
<p>&nbsp;</p>

<h3><a name="_msi_core_tables_group"></a>Core Tables Group</h3>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/core.gif" border=0></p>
<p>
The core group consists of tables describing the fundamental features and components of the application and the installer package. Developers of install packages should therefore consider how to populate these tables first because the organization of much of the database will become apparent from the content of this group.
<ul>
<li>
The <a href="tref_0a91.htm">Feature table</a> lists all features belonging to the application.</li>
<li>
The <a href="tref_83qd.htm">Condition table</a> contains the conditional expressions that determine whether or not a particular feature will be installed.</li>
<li>
The <a href="tref_52hx.htm">FeatureComponents table</a> describes which components belong to each feature.</li>
<li>
The <a href="tref_09np.htm">Component table</a> lists all components belonging to the installation.</li>
<li>
The <a href="tref_6an9.htm">Directory table</a> lists the directories that are needed during the installation. Because each component must be associated with one and only one directory, the Component table is closely related to this table and has an external key to the Directory table.</li>
<li>
The <a href="tref_7xt1.htm">PublishComponent table</a> lists the features and components that are published for use by other applications. <a href="over_5lgn.htm">Assigning and publishing</a> are the two types of feature advertisement.</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_file_tables_group"></a>File Tables Group</h3>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/filegrp.gif" border=0></p>
<p>
An installer package developer should consider populating the file table group of tables after breaking the application into <a href="over_8p83.htm">components and features</a> and after populating the <a href="novr_29f4.htm">core tables group</a>. The file table group contains all of the files belonging to the installation and most of these files are listed in the <a href="tref_4n6t.htm">File table</a>. The <a href="tref_6an9.htm">Directory table</a> is not shown in the figure but is closely related to the file table group. The Directory table gives the directory structure of the installation. Every file belongs to one and only one component and no component belongs to more than one directory of the same level; therefore, because the File table and Directory table have an external key into the Component table, the database contains the entire structure of the installation. This fact become important when searching for applications.</p>
<p>
The file group of tables contains all of the tables that are related to files.
<ul>
<li>
The <a href="tref_4n6t.htm">File table</a> lists files belonging to the installation. Files that are not listed in the File table include disk files, which are listed in Media table.  Because every file belongs to a component, the File table has an external key into the Component table</li>
<li>
The <a href="tref_9tnp.htm">Font table</a> lists font files to be registered with the system.</li>
<li>
The <a href="tref_6rxh.htm">Resource table</a> lists resource data files to be inserted into executables or DLLs.</li>
<li>
The <a href="tref_0llx.htm">SelfReg table</a> lists module files of the installation that are self-registered.</li>
<li>
The <a href="tref_4mlh.htm">Media table</a> lists the source media and disks belonging to the installation.</li>
<li>
The <a href="tref_47l1.htm">BindImage table</a> lists files that are bound to DLLs imported by executables. </li>
<li>
The <a href="tref_5un9.htm">MoveFile table</a> specifies which files are moved during the installation.</li>
<li>
The <a href="tref_310l.htm">DuplicateFile table</a> specifies which files are duplicated during the installation.</li>
<li>
The <a href="tref_56jp.htm">IniFile table</a> The IniFile table lists the .ini files and the information that the application needs to set in the file.</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_registry_tables_group"></a>Registry Tables Group</h3>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
<img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/images/registry.gif" border=0></p>
<p>
The installer has specific tables for the different types of registry entries. When populating the registry tables group it is important to try to minimize the number of entries put into the <a href="tref_3obp.htm">Registry table</a> and maximize the use of the other, specific, registry tables. This is because the installer cannot distinguish between different types of registry entries in the Registry table and cannot use the internal logic necessary to take full advantage of all of the installer features. For example, making registry entries into specific tables maximizes the benefits to the application from advertising applications and features. </p>
<p>
The figure shows the registry entry group of tables and as well as the <a href="tref_09np.htm">Component table</a>, <a href="tref_0a91.htm">Feature table</a>, and <a href="tref_4n6t.htm">File table</a>. Although the latter are not directly involved with populating the registry, they are included in the figure because they are essential to the logic of the registry entry group .</p>
<p>
The registry entry group contain the following tables of specific registry entries
<ul>
<li>
The <a href="tref_3obp.htm">Registry table</a> holds the information that the application needs to put into the system registry.</li>
<li>
The <a href="tref_219h.htm">Extension table</a> contains all of the extensions your application uses along with the features and components associated with the extensions. </li>
<li>
The <a href="tref_3kdh.htm">Verb table</a> associates command-verb information with the file extensions listed in the <a href="tref_219h.htm">Extension table</a>. This results in an indirect link between the Verb and Features table that is needed for feature advertisement.</li>
<li>
The <a href="tref_3085.htm">TypeLib table</a> provides information that needs to be placed in the registry for the advertisement and registration of type libraries.</li>
<li>
The <a href="tref_3sh1.htm">MIME table</a> associates a MIME context type with a CLSID or a file extension. This results in a path between the MIME and Feature Table that is needed for feature advertisement. </li>
<li>
The <a href="tref_0llx.htm">SelfReg table</a> provides information needed to self-register modules. Self-registration is provided by the installer only for backward compatibility and it is not recommended as a method for populating the registry, however if there are any modules in your application that must register themselves, use the SelfReg table.</li>
<li>
The <a href="tref_7vmt.htm">Icon table</a> provides icon information which is copied to a file as a part of product advertisement. </li>
<li>
The <a href="tref_5n8l.htm">Class table</a> is used to register Class IDs and other information for COM objects. This table contains COM server-related information that must be generated as a part of the product advertisement.</li>
<li>
The <a href="tref_4x5x.htm">ProgId table</a> associates program IDs with class IDs.</li>
<li>
</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_system_tables_group"></a>System Tables Group</h3>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
The tables of the system tables group track the tables and columns of the installation database. 
<ul>
<li>
The <a href="tref_2fl1.htm">_Tables table</a> tracks all the tables in the database. This includes tables that you may have created for your own custom actions. Query this table to find out if a table exists.</li>
<li>
The <a href="tref_4rj9.htm">_Columns table</a> tracks every column in the installation database. Query this table to find out if a given column exists.</li>
<li>
The <a href="tref_8fl1.htm">_Validation table</a>. The _Validation table tracks the types and allowed ranges of every column in the database. The _Validation table is used during the database validation process to ensure that all columns are accounted for and have the correct values. This table is not shipped with the installer database.</li>
<li>
The <a href="tref_2yjp.htm">_Sequence Table</a> is used during the database validation process to ensure that all sequenced actions are in the correct order. The _Sequence table lists all the sequencing restrictions of all actions used in the installer database. </li>
<li>
The <a href="tref_45id.htm">_InstallValidate Table</a> is used with the _Sequence table during the validation process to ensure that the actions occur in the correct order.</li>
<li>
The <a href="tref_5e1x.htm">_Required Table</a> tracks the number of primary keys for all the tables in the database. It is only used during the database validation process.</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_locator_tables_group"></a>Locator Tables Group</h3>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Locator Tables Group of tables are used to locate files and applications. To search for a file first determine the file signature and then locate the file. The Locator tables are used to search the registry, installer configuration data, directory tree, or .ini files for the unique signature of a file. The file signature can then be checked in the <a href="tref_149x.htm">Signature table</a> to make sure a particular file is really the file being sought and not another file with the same name. If a record in a locator table does not contain a key into the Signature table, then the record refers to a directory and not a file.</p>
<p>
The component controlling a file is found in the <a href="tref_4n6t.htm">File table</a> through the external key to the <a href="tref_09np.htm">Component table</a>. The installer resolves the location of a file through the Component table because every file belongs to one component. The location of a component is found through an external key in the Component table to the <a href="tref_6an9.htm">Directory table</a>.</p>
<p>
The location of an application is found by searching for files that make up the application. The installer also provides two tables for searching for previous versions of an application: the <a href="tref_0w9x.htm">AppSearch table</a> and the <a href="tref_8nad.htm">CCPSearch table</a>.</p>
<p>
The following tables make up the Locator tables group and are used to determine the file signature.
<ul>
<li>
The <a href="tref_91wl.htm">RegLocator table</a> holds the information needed to search for a file or directory in the registry.</li>
<li>
The <a href="tref_00o5.htm">IniLocator table</a> holds the information needed to search for a .ini file. The .ini file must be present in the default Microsoft  Windows  directory.</li>
<li>
The <a href="tref_771h.htm">CompLocator table</a> holds the information needed to search for a file or a directory using the installer's configuration data.</li>
<li>
The <a href="tref_3azp.htm">DrLocator table</a> holds the information needed to search for a file or directory in the directory tree.</li>
<li>
The <a href="tref_0w9x.htm">AppSearch table</a> contains the properties that must be set to the search result of a corresponding file signature.</li>
<li>
The <a href="tref_8nad.htm">CCPSearch table</a> contains the list of file signatures, at least one of which needs to be present on a user's computer for the Compliance Checking Program (CCP). .</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_program_information_tables_group"></a>Program Information Tables Group</h3>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Program Information Tables group contain important information that used throughout the installation.
<ul>
<li>
The <a href="tref_21d1.htm">Property table</a> provides a means to specify all of the <a href="prop_1xyr.htm">properties</a> of an installation.</li>
<li>
The <a href="tref_04px.htm">Binary table</a> holds the binary data for items such as bitmaps, animations, and icons. The binary table is also used to store data for custom actions. This table can contain a bitmap for a billboard, the icon for your program, or the executable form of a custom action.</li>
<li>
The <a href="tref_5dk5.htm">Error table</a> is used to look up error message formatting templates when processing errors with an error code set. This is for the usual case where there is no formatting template set. The installer has its own error processing mechanism. Errors are passed as records.</li>
<li>
<a href="tref_2i91.htm">Shortcut table</a> the shortcut table holds the information the application needs to create Shortcuts on the user's computer.</li>
<li>
The <a href="tref_9u5h.htm">ReserveCost table</a> contains the disk space necessary for each component to work properly.</li>
</ul>
<p>&nbsp;</p>

<h3><a name="_msi_installation_procedure_tables_group"></a>Installation Procedure Tables Group</h3>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The tables in the Installation Procedure group control tasked performed during the installation by <a href="acts_4lmb.htm">standard actions</a> and <a href="cact_5t2r.htm">custom actions</a>.</p>
<p>
Some of the tables in this group control a high level action by providing a sequence of actions. Each of the following sequence tables controls a portion of a high level action. 
<ul>
<li>
The <a href="tref_1git.htm">InstallUISequence table</a> </li>
<li>
The <a href="tref_5pid.htm">InstallExecuteSequence table</a> </li>
<li>
The <a href="tref_5lnp.htm">AdminUISequence table</a> </li>
<li>
The <a href="tref_70f9.htm">AdminExecuteSequence table</a> </li>
<li>
The <a href="tref_3rvp.htm">AdvtUISequence table</a> </li>
<li>
The <a href="tref_5mn9.htm">AdvtExecuteSequence table</a> </li>
</ul>
<p>
There may be situations in which an installation needs to do something that is not possible using only <a href="acts_4lmb.htm">standard actions</a>. To provide the greatest degree of flexibility, the installer provides setup authors the ability to create their own custom actions. If you have any custom actions, you should register them with the installer by populating the CustomAction Table.
<ul>
<li>
The <a href="tref_71b9.htm">CustomAction table</a> provides the means of integrating custom code and data into the installation process. The code that is executed can be a stream contained within the database, a recently installed file, or an existing executable.</li>
</ul>
<p>
Developers of installer packages will populate the Upgrade Table to create an installer package that upgrades an existing product.
<ul>
<li>
The <a href="tref_4qxx.htm">Upgrade table</a> contains information on how the installer should perform an upgrade of a product and how to handle installations when related versions of the product are already installed.</li>
</ul>
<p>
The following tables extend the installer's capabilities to manipulate files and folders during the installation.
<ul>
<li>
The <a href="tref_7gth.htm">RemoveFile table</a> contains a list of files that are removed during the installation. </li>
<li>
The <a href="tref_9k6d.htm">RemoveIniFile table</a> contains the information an application needs to remove from .ini files.</li>
<li>
The <a href="tref_3wmd.htm">RemoveRegistry table</a> contains the information which is deleted from the system registry when the corresponding component is selected to be installed.</li>
<li>
The <a href="tref_152d.htm">CreateFolder table</a> lists the folders that must be created during the installation. Although the installer creates folders as they are needed, these are removed as soon as they are empty. Folders list in the CreateFolder table are not deleted until the component is uninstalled.</li>
<li>
The <a href="tref_5un9.htm">MoveFile table</a> contains a list of files to be moved or copied from a specified source directory on the user's computer to a destination directory. It is not necessary to use the MoveFile table to describe the files associated with the components you are installing.</li>
</ul>
<p>
To set up necessary conditions that must be met to initiate the installation populate the LaunchCondition table. 
<ul>
<li>
The <a href="tref_90f9.htm">LaunchCondition table</a> contains a list of conditions, all of which must be satisfied for the action to succeed.</li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_using_the_installer_database"></a>Using the Installer Database</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The database enables the developer of an installation package to control the transfer of an application from a source to a target image. The layout of both the source and target images of the application are specified in the <a href="tref_6an9.htm">Directory table</a> and the actions that install the application are specified in six sequence tables: 
<ul>
<li>
The <a href="tref_1git.htm">InstallUISequence table</a> </li>
<li>
The <a href="tref_5pid.htm">InstallExecuteSequence table</a> </li>
<li>
The <a href="tref_5lnp.htm">AdminUISequence table</a> </li>
<li>
The <a href="tref_70f9.htm">AdminExecuteSequence table</a> </li>
<li>
The <a href="tref_3rvp.htm">AdvtUISequence table</a> </li>
<li>
The <a href="tref_5mn9.htm">AdvtExecuteSequence table</a> </li>
</ul>
<p>
The following topics describe how to use these tables:
<ul>
<li>
<a href="novr_3wth.htm">Using the Directory Table</a></li>
<li>
<a href="novr_3mqt.htm">Using a Sequence Table</a></li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_using_the_directory_table"></a>Using the Directory Table</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The <a href="tref_6an9.htm">Directory table</a> indicates the layout of your application. The following is an example of a Directory table.</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=33%>Directory</th>
<th align=left width=33%>Directory_Parent</th>
<th align=left width=34%>DefaultDir</th>
</tr>
<tr valign=top>
<td width=33%>TARGETDIR</td>
<td width=33%></td>
<td width=34%>SOURCEDIR</td>
</tr>
<tr valign=top>
<td width=33%>EXEDIR</td>
<td width=33%>TARGETDIR</td>
<td width=34%>App</td>
</tr>
<tr valign=top>
<td width=33%>DLLDIR</td>
<td width=33%>EXEDIR</td>
<td width=34%>Bin</td>
</tr>
<tr valign=top>
<td width=33%>DesktopFolder</td>
<td width=33%>TARGETDIR</td>
<td width=34%>Desktop</td>
</tr>
</table><br>
<p>
Each row of the Directory table indicates a directory both at the source and the target. For example, assume the installation package resides at \\applications\source\. Because the Directory_Parent field of the first row is Null, this record indicates the root directories for both the source and the target. For the source, the value of this directory is given by the DefaultDir field. The <a href="pref_6uwp.htm">SOURCEDIR property</a> defaults to the location of the installation package. Thus, unless the SOURCEDIR property is overridden, the root source directory is \\applications\source\.</p>
<p>
The Directory field of the first record indicates the location of the root target directory. In this case, the value of the <a href="pref_73ax.htm">TARGETDIR property</a> indicates this directory. Typically, the value of the TARGETDIR property is set at the command line or through a user interface. In this case, assume the TARGETDIR property is set to C:\Program Files\Target\.</p>
<p>
For the second record, the Directory_Parent field is not Null. Therefore, this record indicates a non-root directory for both the source and the target. For a non-root source directory, the source directory indicated by the record described in the Directory_Parent field is the parent directory. For the second record, the Directory_Parent field is TARGETDIR. As shown earlier, the source directory indicated by the TARGETDIR record resolved to \\applications\source\. Thus, the source directory indicated by the second record is \\applications\source\App\.</p>
<p>
A similar process works for the target directory. The value of the parent directory for the target directory described in the second record is the target directory resolved by the Directory_Parent field. Again, the Directory_Parent field contains the value TARGETDIR. This indicates the first record that resolves to a target directory of C:\Program Files\Target\. The Directory field contains an author-defined property called EXEDIR. If this property is set, then its value gives the full path of the directory. Thus, if this property is set to C:\Data\Common\, the value of the target directory indicated by the second record is C:\Data\Common\. If it is not set, the target directory takes the name given by the DefaultDir field. In this case, the target directory is C:\Program Files\Target\App\.</p>
<p>
The same process works for the third record. If EXEDIR and DLLDIR are not set, the target directory is C:\Program Files\Target\App\Bin, and the source directory is \\applications\source\App\Bin\.</p>
<p>
The fourth record uses the <a href="pref_4g6x.htm">DesktopFolder property</a>. If the location of the user's desktop is C:\Winnt\Profiles\User\Desktop\, the target directory resolves to C:\Winnt\Profiles\User\Desktop\. The source directory resolves to \\applications\source\Desktop\.</p>
<p>
There are two additional syntax features that can be used in the DefaultDir column of the Directory table. For a non-root source directory, a period (.) entered in the DefaultDir column indicates that the directory should be located in its parent directory without a subdirectory. To specify different source and target directory paths, separate the target and source paths in the DefaultDir column with a colon as follows: [targetpath]:[sourcepath]. These features can be used together to add levels to either the source or target paths for a single directory. For example, consider this example of a Directory table.:</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=33%>Directory</th>
<th align=left width=33%>Directory_Parent</th>
<th align=left width=34%>DefaultDir</th>
</tr>
<tr valign=top>
<td width=33%>TARGETDIR</td>
<td width=33%></td>
<td width=34%>SOURCEDIR</td>
</tr>
<tr valign=top>
<td width=33%>MyAppDir</td>
<td width=33%>TARGETDIR</td>
<td width=34%>MyApp</td>
</tr>
<tr valign=top>
<td width=33%>BinDir</td>
<td width=33%>MyAppDir</td>
<td width=34%>Bin</td>
</tr>
<tr valign=top>
<td width=33%>Binx86Dir</td>
<td width=33%>BinDir</td>
<td width=34%>.:x86</td>
</tr>
<tr valign=top>
<td width=33%>BinAlphaDir</td>
<td width=33%>BinDir</td>
<td width=34%>.:Alpha</td>
</tr>
</table><br>
<p>
The source and target paths resolve for the MyAppDir, BinDir, Binx86Dir, and BinAlphaDir rows as follows. </p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=21%>Record</th>
<th align=left width=35%>Target Paths</th>
<th align=left width=44%>Source Paths</th>
</tr>
<tr valign=top>
<td width=21%>MyAppDir:</td>
<td width=35%>[TARGETDIR]MyApp</td>
<td width=44%>[SOURCEDIR]MyApp</td>
</tr>
<tr valign=top>
<td width=21%>BinDir:</td>
<td width=35%>[TARGETDIR]MyApp\Bin</td>
<td width=44%>[SOURCEDIR]MyApp\Bin</td>
</tr>
<tr valign=top>
<td width=21%>Binx86Dir:</td>
<td width=35%>[TARGETDIR]MyApp\Bin</td>
<td width=44%>[SOURCEDIR]MyApp\Bin\x86</td>
</tr>
<tr valign=top>
<td width=21%>BinAlphaDir:</td>
<td width=35%>[TARGETDIR]MyApp\Bin</td>
<td width=44%>[SOURCEDIR]MyApp\Bin\Alpha</td>
</tr>
</table><br>
<p>&nbsp;</p>

<h2><a name="_msi_using_a_sequence_table"></a>Using a Sequence Table</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The authoring of the sequence tables is an essential part of developing an installer package because these tables specify the flow of the installation process. Sequence tables are the only place in an installer package where the flow can be specified. The flow is always linear and there can be no branching or looping.</p>
<p>
There are six sequence tables in the installer database:
<ul>
<li>
The <a href="tref_1git.htm">InstallUISequence table</a> </li>
<li>
The <a href="tref_5pid.htm">InstallExecuteSequence table</a> </li>
<li>
The <a href="tref_5lnp.htm">AdminUISequence table</a> </li>
<li>
The <a href="tref_70f9.htm">AdminExecuteSequence table</a> </li>
<li>
The <a href="tref_3rvp.htm">AdvtUISequence table</a> </li>
<li>
The <a href="tref_5mn9.htm">AdvtExecuteSequence table</a> </li>
</ul>
<p>
Upon the execution of one of the top-level actions, <a href="aref_986m.htm">INSTALL</a>, <a href="aref_2o8e.htm">ADVERTISE</a>, and <a href="aref_4hbi.htm">ADMIN</a>, the installer begins advancing through the sequence of actions listed in one of the user interface, execution, or advertise sequence tables. The installer contains internal logic that determines which of the sequence tables to use.
<ul>
<li>
The user interface (UI) sequence tables contain the exit dialogs and actions coming before the <a href="aref_9fzi.htm">InstallValidate action</a>. Actions from InstallValidate to the end of the install sequence are located in the execution sequence tables. The actions needed to advertise products and features are located in the advertise sequence tables. </li>
<li>
A typical UI sequence table will begin with costing initialization actions, then the user interface actions, and then the <a href="aref_3b1q.htm">ExecuteAction action</a>, which starts the execution of the installation. Here is an example of a sequence table.</li>
</ul>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=33%>Action</th>
<th align=left width=42%>Condition</th>
<th align=left width=25%>Sequence</th>
</tr>
<tr valign=top>
<td width=33%><a href="aref_6jhq.htm">LaunchConditions</a></td>
<td width=42%></td>
<td width=25%>10</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_16zy.htm">AppSearch</a></td>
<td width=42%></td>
<td width=25%>30</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_77se.htm">CCPSearch</a></td>
<td width=42%>CCP_TEST</td>
<td width=25%>40</td>
</tr>
<tr valign=top>
<td width=33%>CCPDialog</td>
<td width=42%>NOT_CCP_SUCCESS</td>
<td width=25%>50</td>
</tr>
<tr valign=top>
<td width=33%>MyCustomConfig</td>
<td width=42%>NOT <a href="pref_8ws9.htm">Installed</a></td>
<td width=25%>80</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_4bam.htm">CostInitialize</a></td>
<td width=42%></td>
<td width=25%>90</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_2f8u.htm">FileCost</a></td>
<td width=42%></td>
<td width=25%>100</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_22we.htm">CostFinalize</a></td>
<td width=42%></td>
<td width=25%>110</td>
</tr>
<tr valign=top>
<td width=33%>InstallDialog</td>
<td width=42%>NOT <a href="pref_8ws9.htm">Installed</a></td>
<td width=25%>120</td>
</tr>
<tr valign=top>
<td width=33%>MaintenanceDialog</td>
<td width=42%><a href="pref_8ws9.htm">Installed</a> AND NOT <a href="pref_31tl.htm">Resume</a></td>
<td width=25%>130</td>
</tr>
<tr valign=top>
<td width=33%>ActionDialog</td>
<td width=42%></td>
<td width=25%>150</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_529a.htm">RegisterProduct</a></td>
<td width=42%></td>
<td width=25%>170</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_9fzi.htm">InstallValidate</a></td>
<td width=42%></td>
<td width=25%>210</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_3hym.htm">InstallFiles</a></td>
<td width=42%></td>
<td width=25%>330</td>
</tr>
<tr valign=top>
<td width=33%>MyCustomAction</td>
<td width=42%>$MyComponent &gt; 2</td>
<td width=25%>440</td>
</tr>
<tr valign=top>
<td width=33%><a href="aref_8l9q.htm">InstallFinalize</a></td>
<td width=42%></td>
<td width=25%>510</td>
</tr>
</table><br>
<p>
The sequence tables have three columns: Action, Condition, and Sequence. The Action column names the standard or custom action, or user interface wizard, the installer will execute. The Sequence column indicates the place of the record in the sequence and each record in the sequence table is sampled in order. The Condition column is a logical expression that causes the action to be executed if the expression is True and skipped if the expression is False. Conditions can be thought of as jumps and so the linear flow may not execute every action.</p>
<p>
The following actions in this sequence table are defined by the installer and are therefore examples of <a href="acts_4lmb.htm">standard actions</a>. </p>
<p>
<a href="aref_6jhq.htm">LaunchConditions</a><br>
<a href="aref_16zy.htm">AppSearch</a><br>
<a href="aref_77se.htm">CCPSearch</a><br>
<a href="aref_4bam.htm">CostInitialize</a><br>
<a href="aref_2f8u.htm">FileCost</a><br>
<a href="aref_22we.htm">CostFinalize</a><br>
<a href="aref_529a.htm">RegisterProduct</a><br>
<a href="aref_3hym.htm">InstallFiles</a><br>
<a href="aref_8l9q.htm">InstallFinalize</a></p>
<p>
The following actions were defined by the table's author and are therefore examples of <a href="cact_5t2r.htm">custom actions</a> and must be listed in the <a href="tref_71b9.htm">CustomAction table</a>.</p>
<p>
MyCustomConfig<br>
MyCustomAction</p>
<p>
The remaining entries in the Action field are dialogs. They therefore must be entries into the <a href="tref_51wl.htm">Dialog table</a>.</p>
<p>
CCPDialog<br>
InstallDialog<br>
MaintenanceDialog<br>
ActionDialog</p>
<p>
The Condition column causes the installer to skip the action if the property or expression in this field is False. The <a href="pref_8ws9.htm">Installed property</a> and the <a href="pref_31tl.htm">Resume property</a> are example of properties that are set by the installer. The Installed property is set to true if the product is already installed and the Resume property is set if resuming a suspended installation. The CCP_TEST and the NOT_CCP_SUCCESS properties are examples of properties that can be set at the command line by the user installing the application. </p>
<p>
All actions will therefore run in sequence with the following conditional steps. 
<ul>
<li>
The CPPSearch is run only if CCP_TEST is set.</li>
<li>
CCPDialog is run only if NOT_CCP_SUCCESS is set.</li>
<li>
MaintenanceDialog is run only if this product is already installed and if this is not an installation that is being resume after being suspended.</li>
<li>
MyCustomAction is run only if the expression in the Condition column is True. The expression $MyComponent &gt; 2 refers to the action state of the component called MyComponent. This condition indicates that MyCustomAction should only be run if MyComponent is set to be installed. For more information on Action states and Selection states, see the <a href="vref_84xl.htm"><b>FeatureRequestState</b> property</a>, the <a href="tref_0a91.htm">Feature table</a>, and the <a href="aref_3hym.htm">InstallFiles action</a>.</li>
</ul>
<p>
For more examples of properties see <a href="prop_29tf.htm">Using Properties</a> and for more information on how expressions are evaluated see <a href="qref_6je6.htm">MsiEvaluateCondition</a>.</p>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_installer_database_reference"></a>Installation Database Reference</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The material in this section is intended for developers who are writing their own setup programs and developers who want to learn more about the Microsoft  Windows  installer database tables. For general information on the installer, see <a href="over_2fjm.htm">About Windows Installer</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_installation_database_tables"></a>Installation Database Tables</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Following is a list of the Microsoft  Windows  installer database tables:
<ul>
<li>
<a href="tref_7het.htm">ActionText Table</a></li>
<li>
<a href="tref_70f9.htm">AdminExecuteSequence Table</a></li>
<li>
<a href="tref_5lnp.htm">AdminUISequence Table</a></li>
<li>
<a href="tref_5mn9.htm">AdvtExecuteSequence Table</a></li>
<li>
<a href="tref_3rvp.htm">AdvtUISequence Table</a></li>
<li>
<a href="tref_0w9x.htm">AppSearch Table</a></li>
<li>
<a href="tref_78it.htm">BBControl Table</a></li>
<li>
<a href="tref_0c4l.htm">Billboard Table</a></li>
<li>
<a href="tref_04px.htm">Binary Table</a></li>
<li>
<a href="tref_47l1.htm">BindImage Table</a></li>
<li>
<a href="tref_8nad.htm">CCPSearch Table</a></li>
<li>
<a href="tref_3fmt.htm">CheckBox Table</a></li>
<li>
<a href="tref_5n8l.htm">Class Table</a></li>
<li>
<a href="tref_9wit.htm">ComboBox Table</a></li>
<li>
<a href="tref_771h.htm">CompLocator Table</a></li>
<li>
<a href="tref_09np.htm">Component Table</a></li>
<li>
<a href="tref_83qd.htm">Condition Table</a></li>
<li>
<a href="tref_6nad.htm">Control Table</a></li>
<li>
<a href="tref_4vhh.htm">ControlCondition Table</a></li>
<li>
<a href="tref_6k11.htm">ControlEvent Table</a></li>
<li>
<a href="tref_152d.htm">CreateFolder Table</a></li>
<li>
<a href="tref_71b9.htm">CustomAction Table</a></li>
<li>
<a href="tref_51wl.htm">Dialog Table</a></li>
<li>
<a href="tref_6an9.htm">Directory Table</a></li>
<li>
<a href="tref_3azp.htm">DrLocator Table</a></li>
<li>
<a href="tref_310l.htm">DuplicateFile table</a></li>
<li>
<a href="tref_025h.htm">Environment table</a></li>
<li>
<a href="tref_5dk5.htm">Error Table</a></li>
<li>
<a href="tref_6m3p.htm">EventMapping Table</a></li>
<li>
<a href="tref_219h.htm">Extension Table</a></li>
<li>
<a href="tref_0a91.htm">Feature Table</a></li>
<li>
<a href="tref_52hx.htm">FeatureComponents Table</a></li>
<li>
<a href="tref_4n6t.htm">File Table</a></li>
<li>
<a href="tref_9tnp.htm">Font Table</a></li>
<li>
<a href="tref_7vmt.htm">Icon Table</a></li>
<li>
<a href="tref_56jp.htm">IniFile Table</a></li>
<li>
<a href="tref_00o5.htm">IniLocator Table</a></li>
<li>
<a href="tref_5pid.htm">InstallExecuteSequence Table</a></li>
<li>
<a href="tref_1git.htm">InstallUISequence Table</a></li>
<li>
<a href="tref_90f9.htm">LaunchCondition Table</a></li>
<li>
<a href="tref_5f1h.htm">ListBox Table</a></li>
<li>
<a href="tref_0vs5.htm">ListView Table</a></li>
<li>
<a href="tref_4mlh.htm">Media Table</a></li>
<li>
<a href="tref_3sh1.htm">MIME Table</a></li>
<li>
<a href="tref_5un9.htm">MoveFile Table</a></li>
<li>
<a href="tref_0mat.htm">ODBCAttribute Table</a></li>
<li>
<a href="tref_359h.htm">ODBCDataSource Table</a></li>
<li>
<a href="tref_457p.htm">ODBCDriver Table</a></li>
<li>
<a href="tref_3yat.htm">ODBCSourceAttribute Table</a></li>
<li>
<a href="tref_6msl.htm">ODBCTranslator Table</a></li>
<li>
<a href="tref_0h5x.htm">Patch Table</a></li>
<li>
<a href="tref_8put.htm">PatchPackage Table</a></li>
<li>
<a href="tref_4x5x.htm">ProgId Table</a></li>
<li>
<a href="tref_21d1.htm">Property Table</a></li>
<li>
<a href="tref_7xt1.htm">PublishComponent Table</a></li>
<li>
<a href="tref_4t7p.htm">RadioButton Table</a></li>
<li>
<a href="tref_3obp.htm">Registry Table</a></li>
<li>
<a href="tref_91wl.htm">RegLocator Table</a></li>
<li>
<a href="tref_7gth.htm">RemoveFile Table</a></li>
<li>
<a href="tref_9k6d.htm">RemoveIniFile Table</a></li>
<li>
<a href="tref_3wmd.htm">RemoveRegistry Table</a></li>
<li>
<a href="tref_9u5h.htm">ReserveCost Table</a></li>
<li>
<a href="tref_6rxh.htm">Resource Table</a></li>
<li>
<a href="tref_0llx.htm">SelfReg Table</a></li>
<li>
<a href="tref_1691.htm">ServiceControl Table</a></li>
<li>
<a href="tref_81r9.htm">ServiceInstall Table</a></li>
<li>
<a href="tref_2i91.htm">Shortcut Table</a></li>
<li>
<a href="tref_149x.htm">Signature Table</a></li>
<li>
<a href="tref_30px.htm">TextStyle Table</a></li>
<li>
<a href="tref_3085.htm">TypeLib Table</a></li>
<li>
<a href="tref_0vz9.htm">UIText Table</a></li>
<li>
<a href="tref_4qxx.htm">Upgrade Table</a></li>
<li>
<a href="tref_3kdh.htm">Verb Table</a></li>
<li>
<a href="tref_8fl1.htm">_Validation Table</a></li>
<li>
<a href="tref_4rj9.htm">_Columns Table</a></li>
<li>
<a href="tref_45id.htm">_InstallValidate Table</a></li>
<li>
<a href="tref_5e1x.htm">_Required Table</a></li>
<li>
<a href="tref_2yjp.htm">_Sequence Table</a></li>
<li>
<a href="tref_2fl1.htm">_Tables Table</a></li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_column_data_types"></a>Column Data Types</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The columns of the database tables are formatted in one of the following data types:
<ul>
<li>
<a href="#_msi_text">Text</a></li>
<li>
<a href="#_msi_uppercase">UpperCase</a></li>
<li>
<a href="#_msi_lowercase">LowerCase</a></li>
<li>
<a href="#_msi_integer">Integer</a></li>
<li>
<a href="#_msi_doubleinteger">DoubleInteger</a></li>
<li>
<a href="#_msi_time_date">Time/Date</a></li>
<li>
<a href="#_msi_identifier">Identifier</a></li>
<li>
<a href="#_msi_property">Property</a></li>
<li>
<a href="#_msi_filename">Filename</a></li>
<li>
<a href="#_msi_wildcardfilename">WildCardFilename</a></li>
<li>
<a href="#_msi_path">Path</a></li>
<li>
<a href="#_msi_paths">Paths</a></li>
<li>
<a href="#_msi_anypath">AnyPath</a></li>
<li>
<a href="#_msi_defaultdir">DefaultDir</a></li>
<li>
<a href="#_msi_regpath">RegPath</a></li>
<li>
<a href="#_msi_formatted">Formatted</a></li>
<li>
<a href="#_msi_keyformatted">KeyFormatted</a></li>
<li>
<a href="#_msi_template">Template</a></li>
<li>
<a href="#_msi_condition">Condition</a></li>
<li>
<a href="#_msi_guid">GUID</a></li>
<li>
<a href="#_msi_version">Version</a></li>
<li>
<a href="#_msi_language">Language</a></li>
<li>
<a href="#_msi_binary">Binary</a></li>
<li>
<a href="#_msi_customsource">CustomSource</a></li>
<li>
<a href="#_msi_cabinet">Cabinet</a></li>
<li>
<a href="#_msi_shortcut">Shortcut</a></li>
</ul>

<h3><a name="_msi_text"></a>Text</h3>
<p>
The Text data type is a text string. No validation is done on this string.</p>

<h3><a name="_msi_uppercase"></a>UpperCase</h3>
<p>
The UpperCase data type is a text string that must be all uppercase.</p>

<h3><a name="_msi_lowercase"></a>LowerCase</h3>
<p>
The LowerCase data type is a text string that must be all lowercase.</p>

<h3><a name="_msi_integer"></a>Integer</h3>
<p>
The Integer data type is a two-byte integer value. Unless otherwise restricted, the range of legal values is from -32,767 to +32,767.</p>

<h3><a name="_msi_doubleinteger"></a>DoubleInteger</h3>
<p>
The DoubleInteger data type is a four-byte integer value. Unless otherwise restricted, the range of legal values is from - 2,147,483,647 to +2,147,483,647.</p>

<h3><a name="_msi_time_date"></a>Time/Date</h3>
<p>
The Time/Date data type has the time and the date stored individually, using unsigned integers as bit fields, packed as follows.</p>
<h4>Time</h4>
<p>
Time is encoded in an unsigned 2-byte integer with the following bit fields:</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=39%>Contents</th>
<th align=left width=29%>Bits</th>
<th align=left width=32%>Value Range</th>
</tr>
<tr valign=top>
<td width=39%>hours</td>
<td width=29%>0 1 2 3 4</td>
<td width=32%>0-23</td>
</tr>
<tr valign=top>
<td width=39%>minutes</td>
<td width=29%>5 6 7 8 9 A</td>
<td width=32%>0-59</td>
</tr>
<tr valign=top>
<td width=39%>2-second intervals</td>
<td width=29%>B C D E F</td>
<td width=32%>0-29</td>
</tr>
</table><br>
<h4>Date</h4>
<p>
Date is encoded in an unsigned 2-byte integer with the following bit fields:</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=22%>Contents</th>
<th align=left width=31%>Bits</th>
<th align=left width=47%>Value Range</th>
</tr>
<tr valign=top>
<td width=22%>year</td>
<td width=31%>0 1 2 3 4 5 6</td>
<td width=47%>0-119 (relative to 1980)</td>
</tr>
<tr valign=top>
<td width=22%>month</td>
<td width=31%>7 8 9 A</td>
<td width=47%>1-12</td>
</tr>
<tr valign=top>
<td width=22%>day</td>
<td width=31%>B C D E F</td>
<td width=47%>1-31</td>
</tr>
</table><br>

<h3><a name="_msi_identifier"></a>Identifier</h3>
<p>
The Identifier data type is a text string. Identifiers may contain letters, digits, underscores (_), or periods (.). However, every identifier must begin with either a letter or an underscore.</p>

<h3><a name="_msi_property"></a>Property</h3>
<p>
The Property data type is a valid <a href="#_msi_identifier">Identifier</a> with the additional syntax "<code>%<i>identifier</i></code>," which represents an environment variable.</p>

<h3><a name="_msi_filename"></a>Filename</h3>
<p>
The Filename data type is a text string containing a file name or folder. By default, the file name is assumed to use short file name syntax; that is, eight-character name, period (.), and 3-character extension. To include a long file name, separate it from the short file name with a vertical bar (|). For example, the following two strings are valid:</p>
<pre><code>status.txt
projec~1.txt|Project Status.txt
 </code></pre>
<p>
Short and long file names must not contain the following characters:</p>
<pre><code>\   ?   |   &gt;  &lt;   :  /  *  "
 </code></pre>
<p>
In addition, short file names must not contain the following characters:</p>
<pre><code>+  ,  ;  =  [  ] 
 </code></pre>
<p>
Short file names may not include a space, although a long file name may. No space is allowed preceding the vertical bar (|) separator for the short file name/long file name syntax. If a space exists after the pipe separator, then the long file name must have a space at the beginning of the file name. No full-path syntax is allowed.</p>

<h3><a name="_msi_wildcardfilename"></a>WildCardFilename</h3>
<p>
The WildCardFilename data type is a <a href="#_msi_filename">Filename</a> that may also contain the wild card characters "?" for any single character or "*" for zero or more occurrences of any character.</p>
<p>
During validation, "*" is treated as representing two or more characters. For example, "weather*.txt" would not pass validation because it does not fit into the eight-character name, period (.), and 3-character extension filename format. However, "weather?.txt" would pass validation.</p>

<h3><a name="_msi_path"></a>Path</h3>
<p>
The Path data type is a text string containing a valid full path. </p>
<p>
The string may also contain a property name enclosed in square brackets (<code>[ ]</code>). In such a case, the name of the property, including the brackets, are replaced in the string by the value of the property. The property name and brackets may not be preceded or succeeded by any alphabetic characters. For example, "<code>\\server\share\[username]</code>" is valid, but "<code>\\server\share\abc[username]</code>" is not.</p>
<p>
Examples:
<ul>
<li>
UNC path: <code>\\server\share</code></li>
<li>
Local drive: <code>c:\temp</code></li>
<li>
With a property name: <code>[DRIVE]\temp</code></li>
</ul>

<h3><a name="_msi_paths"></a>Paths</h3>
<p>
The Paths data type is a text string containing a list of Path data types, separated by semicolons (;).</p>

<h3><a name="_msi_anypath"></a>AnyPath</h3>
<p>
The AnyPath data type is a text string containing either a full <a href="#_msi_path">Path</a> or a relative subpath.</p>
<p>
Examples:
<ul>
<li>
\\server\share\temp</li>
<li>
c:\temp</li>
<li>
\temp</li>
</ul>

<h3><a name="_msi_defaultdir"></a>DefaultDir</h3>
<p>
The DefaultDir data type is a text string containing either a valid <a href="#_msi_filename">Filename</a> or a valid <a href="#_msi_identifier">Identifier</a>. This is used only in the <a href="tref_6an9.htm">Directory table</a>. It must be an identifier if the directory is a root directory. If the directory is a non-root, this value must be a filename or a filename:filename pair. Note that "." is allowed as a file name and has special meaning in the Directory table.</p>

<h3><a name="_msi_regpath"></a>RegPath</h3>
<p>
The RegPath data type is a text string containing a Registry path. Registry paths can include properties, as with the <a href="#_msi_formatted">Formatted</a> data type. A RegPath may not begin or end with a backslash (\). The [#file key] and [$component key] can be embedded in the path or preceded by other characters.</p>

<h3><a name="_msi_formatted"></a>Formatted</h3>
<p>
The Formatted data type is a text string that is processed to resolve embedded property names, table keys, environment variable references, and other special substrings. The following conventions are recognized to resolve the string:
<ul>
<li>
Square brackets ([  ]) or curly braces ({  }) with no matching pair are left in the text.</li>
<li>
If a substring of the form <code>[<i>propertyname</i>]</code> is encountered, it is replaced by the value of the property. If <i><code>propertyname</code></i> is not a valid property, then the substring is left unchanged.<p>
The square brackets may be iterated and the property names are resolved from inside out. For example, suppose the substring <code>[[PropertyA]]</code> appears in the text. First, the value of property PropertyA is retrieved. If the value is a valid property name, such as PropertyB, then the value of PropertyB is retrieved, and the entire substring <code>[[PropertyA]]</code> is substituted with the value of PropertyB. If PropertyA is not a valid property name, or if the value of PropertyA is not a valid property name, then the substring is blank.
</li>
<li>
If a substring of the form <code>[%<i>environmentvariable</i>]</code> is found, the value of the environment variable is substituted for the substring.</li>
<li>
If a substring of the form <code>[\<i>x</i>]</code> is found, it is replaced by the character <i><code>x</code></i> , where <i><code>x</code></i> is one character, without any further processing. Only the first character after the backslash is kept; everything else is removed. </li>
<li>
If a substring is enclosed in curly braces (<code>{ }</code>), and it contains no property names enclosed in square brackets (<code>[ ]</code>), the substring is left unchanged, including the curly braces.</li>
<li>
If a substring is enclosed in curly braces (<code>{ }</code>), and it contains one or more property names enclosed in square brackets (<code>[ ]</code>), then, if all the property names are valid, the text (with the resolved substitutions) is displayed without the curly braces.</li>
<li>
If a substring of the form [~] is found, it is replaced with the Null character. This is used to author REG_MULTI_SZ character strings in the <a href="tref_3obp.htm">Registry table</a>.<p>
If no properties are found, all the text in the braces, including the braces themselves, is removed.
</li>
</ul>

<h3><a name="_msi_keyformatted"></a>KeyFormatted</h3>
<p>
The KeyFormatted data type is a text string, identical to <a href="#_msi_formatted">Formatted</a>, except with the following additional keys:
<ul>
<li>
If a substring of the form <code>[#<i>filekey</i>]</code> is found, it is replaced by the full path of the file, with the value <i><code>filekey</code></i> used as a key into the <a href="tref_4n6t.htm">File table</a>. </li>
<li>
If a substring of the form <code>[$<i>componentkey</i>]</code> is found, it is replaced by the install directory of the component, with the value <i><code>componentkey</code></i> used as a key into the <a href="tref_09np.htm">Component table</a>.<p>
The state of the Action column in the Component table affects the install directory used to replace the substring. If the component is selected to be installed locally, the target directory is used. If the component is selected to run from source, the source directory is used. If the component is not selected or missing, the substring is removed.
</li>
</ul>
<p>
Multiple instances of KeyFormatted properties are allowed and the KeyFormatted properties can be embedded within a string.</p>

<h3><a name="_msi_template"></a>Template</h3>
<p>
The Template data type is a text string that may contain properties that are enclosed in brackets (<code>[ ]</code>). The template type allows all of the <a href="#_msi_formatted">Formatted</a> type formats, plus [<i>1</i>] where <i>1</i> is a number.</p>

<h3><a name="_msi_condition"></a>Condition</h3>
<p>
The Condition data type is a text string containing a valid conditional statement that can be evaluated as True or False.</p>

<h3><a name="_msi_guid"></a>GUID</h3>
<p>
The GUID data type is a text string representing a Class identifier (ID). COM must be able to convert the string to a valid Class ID.</p>

<h3><a name="_msi_version"></a>Version</h3>
<p>
The Version data type is a text string containing a valid version string. A version string has the format</p>
<pre><code><i>xx</i>.<i>xx</i>.<i>xxxx</i>.<i>xxxx</i>
 </code></pre>
<p>
where <i><code>x</code></i> is a digit. Version is only used in the <a href="tref_4n6t.htm">File table</a>. If a file has a version, it must also have a language associated with it. If the language is neutral, specify 0 (zero) in the Language column of the File table.</p>

<h3><a name="_msi_language"></a>Language</h3>
<p>
The Language data type is a text string containing one or more valid numeric language IDs. If there are two or more language IDs, they must be separated by commas.</p>

<h3><a name="_msi_binary"></a>Binary</h3>
<p>
The Binary data type is a binary data stream containing any type of binary data. Examples include a bitmap or executable code.</p>

<h3><a name="_msi_customsource"></a>CustomSource</h3>
<p>
The CustomSource data type is either a valid <a href="#_msi_identifier">Identifier</a> or an external key depending on the Type column of the <a href="tref_71b9.htm">CustomAction table</a>. It can be an external key into the <a href="tref_04px.htm">Binary table</a>, <a href="tref_4n6t.htm">File table</a>, <a href="tref_6an9.htm">Directory table</a>, and <a href="tref_21d1.htm">Property table</a>. Although, as an external key into the Property table, it isn't evaluated because properties can be added at run-time.</p>

<h3><a name="_msi_cabinet"></a>Cabinet</h3>
<p>
The Cabinet data type is usually used in the Cabinet column of the <a href="tref_4mlh.htm">Media table</a>. If the cabinet name is preceded by the pound sign (#), the characters following it are interpreted as a <a href="#_msi_filename">Filename</a>. The (#) is used to denote a cabinet located in a stream inside the database.</p>

<h3><a name="_msi_shortcut"></a>Shortcut</h3>
<p>
The Shortcut data type is usually used in the Target column of the <a href="tref_2i91.htm">Shortcut table</a>. If it contains square brackets (<code>[ ]</code>), the shortcut target is evaluated as a <a href="#_msi_keyformatted">KeyFormatted</a> string. Otherwise, the shortcut is evaluated as an <a href="#_msi_identifier">Identifier</a> and must be a valid foreign key into the <a href="tref_0a91.htm">Feature table</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi__rowstate_column"></a>_RowState Column</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The reserved column name _RowState represents the non-persistent state associated with each table row in an installer database table. The pseudo-column is of type <a href="tref_6b77.htm#_msi_integer">Integer</a>, and the value consists of a set of bit flags. All the bits are readable, but only the UserInfo and Temporary bits can be set. This data is available only as long as the tables are locked or in use (that is, while a view containing the tables exists). The following table shows the attributes a row can have:</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=24%>Name</th>
<th align=left width=18%>Value</th>
<th align=left width=58%>Meaning</th>
</tr>
<tr valign=top>
<td width=24%>iraUserInfo</td>
<td width=18%>0x01</td>
<td width=58%>The attribute is for external use. This value can be updated.</td>
</tr>
<tr valign=top>
<td width=24%>iraTemporary</td>
<td width=18%>0x02</td>
<td width=58%>The row is not persistent. This value can be updated.</td>
</tr>
<tr valign=top>
<td width=24%>iraModified</td>
<td width=18%>0x04</td>
<td width=58%>A row has been updated.</td>
</tr>
<tr valign=top>
<td width=24%>iraInserted</td>
<td width=18%>0x08</td>
<td width=58%>A row has been inserted.</td>
</tr>
<tr valign=top>
<td width=24%>iraMergeFailed</td>
<td width=18%>0x0F</td>
<td width=58%>An attempt was made to merge with non-identical, non-key data.</td>
</tr>
</table><br>
<p>
Bits 6 through 8 are reserved.</p>
<p>&nbsp;</p>

<h1><a name="_msi_actiontext_table"></a>ActionText Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ActionText table contains text to be displayed in a progress dialog and written to the log for actions that take a noticeably long time to execute. The text displayed consists of the action description and optionally formatted data from the action.</p>
<p>
The ActionText table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=25%>Column</th>
<th align=left width=43%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=25%>Action</td>
<td width=43%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=25%>Description</td>
<td width=43%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=25%>Template</td>
<td width=43%><a href="tref_6b77.htm#_msi_template">Template</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action.
<p>
Primary table key.
</dd>
<dt>
Description</dt>
<dd>
Localized description displayed in the progress dialog or written to the log when the action is executing.</dd>
<dt>
Template</dt>
<dd>
Optional localized format template used to format action data records for display during action execution. If no template is supplied, the action data is not displayed.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The entries in the ActionText table typically refer to actions in sequence tables. However, there are other "pseudo-actions" performed by the installer that are not listed in the sequence table but still require text to be specified in this table. These required entries are listed below. The action name and template must be authored exactly as given, but the description may be customized.</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=31%>Action</th>
<th align=left width=34%>Description</th>
<th align=left width=35%>Template</th>
</tr>
<tr valign=top>
<td width=31%>Rollback</td>
<td width=34%>Undoes actions.</td>
<td width=35%>[1]</td>
</tr>
<tr valign=top>
<td width=31%>RollbackCleanup</td>
<td width=34%>Removes old files.</td>
<td width=35%>[1]</td>
</tr>
<tr valign=top>
<td width=31%>GenerateScript</td>
<td width=34%>Generates system operations for action.</td>
<td width=35%>[1]</td>
</tr>
</table><br>
<p>&nbsp;</p>

<h1><a name="_msi_adminexecutesequence_table"></a>AdminExecuteSequence Table</h1>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
The AdminExecuteSequence table lists Admin actions that are executed when the top-level <a href="aref_4hbi.htm">ADMIN action</a> is executed. The columns and Special Terminate Actions definitions are identical to those of the <a href="tref_5pid.htm">InstallExecuteSequence table</a>.</p>
<p>
ADMIN actions in the install sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and any exit dialogs, are located in the <a href="tref_5lnp.htm">AdminUISequence table</a>. ADMIN actions from the InstallValidate action through the end of the install sequence are in the AdminExecuteSequence table. Because the AdminExecuteSequence table needs to stand alone, it has any necessary initialization actions such as LaunchConditions, CostInitialize, FileCost, and CostFinalize.</p>
<p>
The AdminExecuteSequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=34%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=34%>Action</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Condition</td>
<td width=35%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Sequence</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a standard action, user interface wizard, or a custom action listed in the <a href="tref_71b9.htm">CustomAction table</a>.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to False, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the Action Sequencer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=26%>This value</th>
<th align=left width=74%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=26%>-1</td>
<td width=74%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=26%>-2</td>
<td width=74%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=26%>-3</td>
<td width=74%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=26%>-4</td>
<td width=74%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_adminuisequence_table"></a>AdminUISequence Table</h1>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
The AdminUISequence table lists ADMIN actions that are executed when the top-level <a href="aref_4hbi.htm">ADMIN action</a> is executed. The columns and Special Terminate Actions definitions are identical to those of the <a href="tref_1git.htm">InstallUISequence table</a>.</p>
<p>
ADMIN actions in the install sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and any exit dialogs, are located in the AdminUISequence table. All actions from the InstallValidate through the end of the install sequence are in the <a href="tref_70f9.htm">AdminExecuteSequence table</a>. Because the AdminExecuteSequence table needs to stand alone, it has any necessary initialization actions such as <a href="aref_6jhq.htm">LaunchConditions</a>, <a href="aref_4bam.htm">CostInitialize</a>, <a href="aref_2f8u.htm">FileCost</a>, and <a href="aref_22we.htm">CostFinalize</a>, and it has the <a href="aref_3b1q.htm">ExecuteAction action</a>.</p>
<p>
The AdminUISequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=34%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=34%>Action</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Condition</td>
<td width=35%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Sequence</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a standard action, user interface wizard, or a custom action listed in the <a href="tref_71b9.htm">CustomAction table</a>.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to False, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the Action Sequencer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=26%>This value</th>
<th align=left width=74%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=26%>-1</td>
<td width=74%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=26%>-2</td>
<td width=74%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=26%>-3</td>
<td width=74%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=26%>-4</td>
<td width=74%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_advtexecutesequence_table"></a>AdvtExecuteSequence Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The AdvtExecuteSequence table lists advertise actions the installer executes when the top-level <a href="aref_2o8e.htm">ADVERTISE action</a> is executed. The columns and Special Terminate Actions definitions are identical to those of the <a href="tref_5pid.htm">InstallExecuteSequence table</a>.</p>
<p>
Advertise actions in the sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and any exit dialogs, are located in the <a href="tref_3rvp.htm">AdvtUISequence table</a>. All actions from the InstallValidate action through the end of the install sequence are in the AdvExecuteSequence table.</p>
<p>
The AdvtExecuteSequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=33%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=33%>Action</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=33%>Condition</td>
<td width=35%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Sequence</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a built-in action, a custom action, or a user interface wizard.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to expFalse, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the installer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=26%>This value</th>
<th align=left width=74%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=26%>-1</td>
<td width=74%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=26%>-2</td>
<td width=74%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=26%>-3</td>
<td width=74%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=26%>-4</td>
<td width=74%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<p>
The actions that may be in the AdvtExecuteSequence table are:</p>
<p>
<a href="aref_10dq.htm">PublishProduct</a><br>
<a href="aref_8bou.htm">PublishFeatures</a><br>
<a href="aref_2r3i.htm">PublishComponents</a><br>
<a href="aref_04oe.htm">RegisterClassInfo</a><br>
<a href="aref_1epa.htm">RegisterExtensionInfo</a><br>
<a href="aref_9r8u.htm">RegisterMIMEInfo</a><br>
<a href="aref_31ri.htm">RegisterTypeLibraries</a><br>
<a href="aref_7uzy.htm">CreateShortcuts</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_advtuisequence_table"></a>AdvtUISequence Table</h1>
<p>
[This is preliminary documentation and subject to change.]</span> </p>
<p>
The AdvtUISequence table lists advertise actions the installer executes when the top-level <a href="aref_2o8e.htm">ADVERTISE action</a> is called. The columns and Special Terminate Actions definitions are identical to those of the <a href="tref_5pid.htm">InstallExecuteSequence table</a>.</p>
<p>
Advertise actions in the sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and any exit dialogs, are located in the AdvtUISequence table. Advertise actions from the InstallValidate action through the end of the sequence are in the <a href="tref_5mn9.htm">AdvtExecuteSequence table</a>.</p>
<p>
The AdvtUISequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=33%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=33%>Action</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=33%>Condition</td>
<td width=35%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Sequence</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a built-in action, a custom action, or a user interface wizard.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to expFalse, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the installer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=26%>This value</th>
<th align=left width=74%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=26%>-1</td>
<td width=74%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=26%>-2</td>
<td width=74%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=26%>-3</td>
<td width=74%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=26%>-4</td>
<td width=74%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<p>
The actions that may be in the AdvtUISequence table are:</p>
<p>
<a href="aref_10dq.htm">PublishProduct</a><br>
<a href="aref_8bou.htm">PublishFeatures</a><br>
<a href="aref_2r3i.htm">PublishComponents</a><br>
<a href="aref_04oe.htm">RegisterClassInfo</a><br>
<a href="aref_1epa.htm">RegisterExtensionInfo</a><br>
<a href="aref_9r8u.htm">RegisterMIMEInfo</a><br>
<a href="aref_31ri.htm">RegisterTypeLibraries</a><br>
<a href="aref_7uzy.htm">CreateShortcuts</a> </p>
<p>&nbsp;</p>

<h1><a name="_msi_appsearch_table"></a>AppSearch Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The AppSearch table contains the properties that must be set to the search result of a corresponding file signature. </p>
<p>
The AppSearch table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%>Property</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Signature_</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
When the AppSearch action is run, this property is set to the location of the file indicated by the Signature_ column.</dd>
<dt>
Signature_</dt>
<dd>
The Signature_ represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>, <a href="tref_91wl.htm">RegLocator table</a>, <a href="tref_00o5.htm">IniLocator table</a>, <a href="tref_771h.htm">CompLocator table</a>, and <a href="tref_3azp.htm">DrLocator table</a>. 
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is used by the <a href="aref_16zy.htm">AppSearch action</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_bbcontrol_table"></a>BBControl Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The BBControl table contains the controls to be displayed on the specified billboard.</p>
<p>
The BBControl table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=34%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=34%></td>
<td width=35%></td>
<td width=13%></td>
<td width=18%></td>
</tr>
<tr valign=top>
<td width=34%>Billboard_</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>BBControl</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Type</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>X</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Y</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Width</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Height</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Attributes</td>
<td width=35%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Text</td>
<td width=35%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Billboard_</dt>
<dd>
Name of the billboard.
<p>
External key to column one of the <a href="tref_0c4l.htm">Billboard table</a>.
</dd>
<dt>
BBControl</dt>
<dd>
Name of the control. This name must be unique within a billboard but can be repeated on different billboards. Combined with the Billboard_ column, they form the primary key to this table.</dd>
<dt>
Type</dt>
<dd>
The type of the control. For a list of supported control types, see <a href="hand_8mrb.htm">Control Overview</a>. It is not advisable to put any control other than the static ones (that is, text, bitmap, icon) on a billboard. The author can also specify a custom control type. </dd>
<dt>
X</dt>
<dd>
Horizontal coordinate of the upper-left corner of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Y</dt>
<dd>
Vertical coordinate of the upper-left corner of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Width</dt>
<dd>
Width of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Height</dt>
<dd>
Height of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Attributes</dt>
<dd>
A 32-bit word that specifies the attribute flags to be applied to this control. For a list of supported control attributes, see <a href="hand_8mrb.htm">Control Overview</a>.
<p>
Non-negative numbers only.
</dd>
<dt>
Text</dt>
<dd>
A string used to set the initial text contained within a control (if appropriate). If the text is too long to be displayed on the control, the string is truncated. This column may be left blank. If the control is a pushbutton or a checkbox that contains a picture (icon or bitmap), this column is the name of the picture (a key into the <a href="tref_04px.htm">Binary table</a>). It is not possible to show both a picture and text on the same button.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The integer values for x, y, width, and height are in the installer units, not dialog units. An installer unit is equal to one-twelfth the height of the system font. Coordinates for the controls are relative to the billboard.</p>
<p>&nbsp;</p>

<h1><a name="_msi_billboard_table"></a>Billboard Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Billboard table lists the billboards displayed in the full user interface. A billboard is a part of a dialog that dynamically changes on progress or through action data messages.</p>
<p>
The Billboard table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%>Billboard</td>
<td width=37%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Feature_</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Action</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>Ordering</td>
<td width=37%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Billboard</dt>
<dd>
Name of the billboard.</dd>
<dt>
Feature_</dt>
<dd>
An external key into the <a href="tref_0a91.htm">Feature table</a>. The billboard is shown only if this feature is being installed.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Action</dt>
<dd>
The name of an action. The billboard is displayed during the progress messages received from this action.</dd>
<dt>
Ordering</dt>
<dd>
If there is more than one billboard corresponding to an action, they are displayed in the order defined by this column.
<p>
Non-negative numbers only.

</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_binary_table"></a>Binary Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Binary table holds the binary data for items such as bitmaps, animations, and icons. The binary table is also typically used to store data for custom actions.</p>
<p>
The Binary table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Name</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Data</td>
<td width=38%><a href="tref_6b77.htm#_msi_binary">Binary</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Name</dt>
<dd>
A unique key that identifies the particular binary data. If the binary data is for a control, the key appears in the Text column of the associated control in the <a href="tref_6nad.htm">Control table</a>. This key must be unique among all controls requiring binary data.</dd>
<dt>
Data</dt>
<dd>
The unformatted binary data.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_bindimage_table"></a>BindImage Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The BindImage table contains information about each executable that needs to be bound to the DLLs imported by it. </p>
<p>
The BindImage table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>File_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Path</td>
<td width=40%><a href="tref_6b77.htm#_msi_paths">Paths</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File_</dt>
<dd>
The index into the <a href="tref_4n6t.htm">File table</a>. This must be an executable file.
<p>
External key to column one of the File table.
</dd>
<dt>
Path</dt>
<dd>
A list of paths, separated by semicolons, that represent the paths to be searched to find the import DLLs. The list is usually a list of properties, each enclosed within square brackets (<code>[ ]</code>) .
</dd>
</dl>
<h4>Remarks</h4>
<p>
The installer computes the virtual address of each function that is imported from all DLLs, and the computed virtual address is then saved in the importing image's Import Address Table (IAT).</p>
<p>
This table is referred to when the <a href="aref_3ar2.htm">BindImage action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_ccpsearch_table"></a>CCPSearch Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The CCPSearch table contains the list of file signatures, at least one of which needs to be present on a user's computer for the Compliance Checking Program (CCP). </p>
<p>
The CCPSearch table has the following column.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Signature_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Column</h4>
<dl>
<dt>
Signature_</dt>
<dd>
The Signature_ represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>, <a href="tref_91wl.htm">RegLocator table</a>, <a href="tref_00o5.htm">IniLocator table</a>, <a href="tref_771h.htm">CompLocator table</a>, and <a href="tref_3azp.htm">DrLocator table</a>. 
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_77se.htm">CCPSearch action</a> or the <a href="aref_5pgu.htm">RMCCPSearch action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_checkbox_table"></a>CheckBox Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The CheckBox table lists the values for the checkboxes. </p>
<p>
The CheckBox table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=28%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=28%></td>
<td width=39%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=28%>Property</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=28%>Value</td>
<td width=39%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
A named property to be tied to this item.</dd>
<dt>
Value</dt>
<dd>
The value string associated with this item. 
</dd>
</dl>
<h4>Remarks</h4>
<p>
If the checkbox is turned on, the corresponding property is set to the described value. If there is no value specified or this table does not exist, the property is set to its original value when the checkbox is turned on. If the original value is Null, the property is set to "1".</p>
<p>
<b>Formatting</b></p>
<p>
The contents of the Value column are formatted by the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function when the control is created. Therefore, it can contain any expression that the <b>MsiFormatRecord</b> function can interpret. The Value column is formatted only when the control is created, and it is not updated if a property involved in an expression is modified during the life of the control. </p>
<p>&nbsp;</p>

<h1><a name="_msi_class_table"></a>Class Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Class table contains COM server-related information that must be generated as a part of the product advertisement. Each row may generate a set of registry keys and values. The associated ProgId information is included in this table.</p>
<p>
The Class table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=33%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=33%>CLSID</td>
<td width=35%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=33%>Context</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=33%>ProgId_Default</td>
<td width=35%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Description</td>
<td width=35%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Insertable</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>AppId</td>
<td width=35%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>FileTypeMask</td>
<td width=35%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Icon_</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>IconIndex</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>DefInprocHandler</td>
<td width=35%><a href="tref_6b77.htm#_msi_filename">Filename</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Argument</td>
<td width=35%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=33%>Feature_</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=33%>Component_</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
CLSID</dt>
<dd>
The Class identifier (ID) of a COM server.</dd>
<dt>
Context</dt>
<dd>
The server context for this server.
<p>
May be one of the following values:

<p class=indent1>
LocalServer</p>

<p class=indent1>
LocalServer32</p>

<p class=indent1>
InprocServer</p>

<p class=indent1>
InprocServer32</p>
</dd>
<dt>
ProgId</dt>
<dd>
The default Program ID associated with this Class ID.</dd>
<dt>
Description</dt>
<dd>
Localized description associated with the Class ID and Program ID.</dd>
<dt>
Insertable</dt>
<dd>
Writes the Insertable key if it is non-zero and non-null.
<p>
Non-negative numbers only.
</dd>
<dt>
AppId</dt>
<dd>
Application ID containing DCOM information for the associated application (string <a href="tref_6b77.htm#_msi_guid">GUID</a>). Not used in installer version 1.0.</dd>
<dt>
FileTypeMask</dt>
<dd>
Contains information for the HKCR (this CLSID) key. 
<p>
If multiple patterns exist, they must be delimited by a semicolon, and numeric subkeys are generated: 0,1,2...
</dd>
<dt>
Icon_</dt>
<dd>
External key into the <a href="tref_7vmt.htm">Icon table</a> specifying the icon file associated with this CLSID. Is written under the DefaultIcon key associated with the ProgId.
<p>
External key to column one of the Icon table .
</dd>
<dt>
IconIndex</dt>
<dd>
Icon index into the icon file. This can be Null.
<p>
Non-negative numbers only.
</dd>
<dt>
DefInprocHandler</dt>
<dd>
Default inproc handler. 
<p>
May be optionally provided only for Context = LocalServer or LocalServer32. A non-numeric value is treated as a system file that serves as the 32-bit InprocHandler (appearing as the InprocHandler32 value).

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Value</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=48%>1 = default (system)</td>
<td width=52%>16-bit InprocHandler (appearing as the InprocHandler value)</td>
</tr>
<tr valign=top>
<td width=48%>2 = default (system) </td>
<td width=52%>32-bit InprocHandler (appearing as the InprocHandler32 value)</td>
</tr>
<tr valign=top>
<td width=48%>3 = default (system) </td>
<td width=52%>16-bit as well as 32-bit InprocHandlers</td>
</tr>
</table><br>

</dd>
<dt>
Argument</dt>
<dd>
This column is optional only when the Context column is set to the LocalServer or LocalServer32 server context. The text is registered as the argument against the OLE server and is used by OLE for invoking the server.</dd>
<dt>
Feature_</dt>
<dd>
External key into the <a href="tref_0a91.htm">Feature table</a> specifying the feature that provides the COM server.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> specifying the component whose key file provides the COM server.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_04oe.htm">RegisterClassInfo action</a> or the <a href="aref_8wby.htm">UnregisterClassInfo action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_combobox_table"></a>ComboBox Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The lines of a combobox are not treated as individual controls; they are part of some combobox that functions as a control. This table lists the values for all comboboxes.</p>
<p>
The ComboBox table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Property</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Order</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Value</td>
<td width=44%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Text</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
A named property to be tied to this item. All the items tied to the same property become part of the same combobox.</dd>
<dt>
Order</dt>
<dd>
A positive integer used to determine the ordering of the items that appear in a single combobox list. The integers do not have to be consecutive. If a combobox is defined as ordered, all the items should have an Order value. If the combobox is defined as unordered, this column is ignored.
<p>
Positive numbers only.
</dd>
<dt>
Value</dt>
<dd>
The value string associated with this item. Selecting this line of the combobox sets the associated property (specified in Property) to this value. </dd>
<dt>
Text</dt>
<dd>
The visible text to be assigned to the item. If this entry or the entire column is missing, the text defaults to the corresponding entry in Value.
</dd>
</dl>
<h4>Remarks</h4>
<p>
<b>Formatting</b></p>
<p>
The contents of the Value and Text fields are formatted by the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function when the control is created, so they can contain any expression that the <b>MsiFormatRecord</b> function can interpret. The formatting occurs only when the control is created, and it is not updated if a property involved in the expression is modified during the life of the control.</p>
<p>&nbsp;</p>

<h1><a name="_msi_complocator_table"></a>CompLocator Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The CompLocator table holds the information needed to find a file or a directory using the installer configuration data.</p>
<p>
The CompLocator table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>Signature_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>ComponentID</td>
<td width=39%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Type</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Signature_</dt>
<dd>
This column represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>. If the key is absent from the Signature table, the search is assumed to be for the presence of a directory pointed to by the CompLocator Table.</dd>
<dt>
ComponentID</dt>
<dd>
The component ID of the component whose key path is to be used for the search.</dd>
<dt>
Type</dt>
<dd>
A Boolean value that determines if the key path of the component is a file name or a directory location.
<p>
The following table lists valid values.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=24%>This value</th>
<th align=left width=76%>Indicates that the key path represents a</th>
</tr>
<tr valign=top>
<td width=24%>0</td>
<td width=76%>directory</td>
</tr>
<tr valign=top>
<td width=24%>1</td>
<td width=76%>file name</td>
</tr>
</table><br>

</dd>
</dl>
<p>
If this column is absent, the value is assumed to be one (file name).</p>
<h4>Remarks</h4>
<p>
This table's columns are generally not localized. If an author decides to search for products in multiple languages, then there can be a separate entry included in the table for each language.</p>
<p>&nbsp;</p>

<h1><a name="_msi_component_table"></a>Component Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Component table lists components. </p>
<p>
The Component table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%>Component</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=31%>ComponentID</td>
<td width=37%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=31%>Directory_</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=31%>Attributes</td>
<td width=37%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=31%>Condition</td>
<td width=37%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=31%>KeyPath</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Component</dt>
<dd>
Identifies the component record.
<p>
Primary table key.
</dd>
<dt>
ComponentID</dt>
<dd>
A string GUID unique to this component, version, and language.
<p>
Table key.
</dd>
<dt>
Directory_</dt>
<dd>
External key of an entry in the <a href="tref_6an9.htm">Directory table</a>. This is a property name whose value contains the actual path, set either by the <a href="aref_16zy.htm">AppSearch action</a> or with the default setting obtained from the Directory table.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Attributes</dt>
<dd>
Remote execution option.
<p>
The first two bits indicate whether the component can be run from source. The following table lists valid values.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=32%>This value</th>
<th align=left width=68%>Indicates that the item </th>
</tr>
<tr valign=top>
<td width=32%>0 (irsLocalOnly)</td>
<td width=68%>Cannot be run from the source.</td>
</tr>
<tr valign=top>
<td width=32%>1 (irsSourceOnly)</td>
<td width=68%>Can run only from the source.</td>
</tr>
<tr valign=top>
<td width=32%>2 (irsOptional)</td>
<td width=68%>Can run either locally or from the source.</td>
</tr>
</table><br>


<p>
The rest of the significant bits are bit flags.

<p>
The 3rd bit is the irsRegistryKeyPath bit. 

<p>
If the third bit is set, the KeyPath column, if not Null, is interpreted as a key into the <a href="tref_3obp.htm">Registry table</a>. If this bit is not set, the KeyPath column, if not Null, is interpreted as a key into the <a href="tref_4n6t.htm">File table</a>.

<p>
The 4th bit is the icaSharedDllRefCount bit. If the 4th bit is set, the installer will always increment the reference count in the shared DLL registry. If the 4th bit is not set, then the installer will only increment the reference count if it already exists.

<p>
The 5th bit is the icaPermanent bit. If the 5th bit is set then the component will not be removed on uninstall.
</dd>
<dt>
Condition</dt>
<dd>
A conditional statement that indicates if a component should be installed. If the condition is Null or evaluates to True, the component is enabled. If the condition evaluates to False, the component is disabled. If a component is disabled, it will not be installed regardless of the Action state associated with the component. For information on the conditional expression syntax, see the <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a> function.</dd>
<dt>
KeyPath</dt>
<dd>
This value points to the component member that will be used for detection. It is also the path that is returned by the <a href="msi_3fxk.htm"><b>MsiGetComponentPath</b></a> function. If not Null, KeyPath is either the primary key into the File table or the Registry table based on the irsRegistryKeyPath bit in the Attributes column. In both cases, the entity (file or folder) should belong to this component. If Null, the folder of the Component (Component.Directory_) is used as the key path. Two components can not share the same key path value.
</dd>
</dl>
<h4>Remarks</h4>
<p>
For a discussion of the relationship between components and features, see <a href="tref_0a91.htm">Feature Table</a>.</p>
<p>
The installer keeps track of shared DLLs independently of the shared DLL reference count in the registry. If a reference count for a shared DLL exists in the registry, then the installer will always increment the count when it is installing the file and decrement it when it is uninstalling. However, if the icaSharedDllRefCount bit is not set and the reference count does not already exist, the installer will not create one.</p>
<p>
If the icaSharedDllRefCount bit is not set, another application could remove the component even if it is still needed. To see how this could happen, consider the following scenario:
<ul>
<li>
An application that uses the installer installs a shared component.</li>
<li>
The icaSharedDllRefCount is not set and there is no reference count. Thus the installer does not begin a reference count.</li>
<li>
A legacy application that shares this component and does not use the installer is installed.</li>
<li>
The legacy application creates and increments a reference count for the shared component.</li>
<li>
The legacy application is uninstalled.</li>
<li>
The reference count for the shared component is decremented to zero and the component is removed.</li>
<li>
The application using the installer no longer has access to the component.</li>
</ul>
<p>
To avoid this behavior, set the icaSharedDllRefCount bit.</p>
<p>&nbsp;</p>

<h1><a name="_msi_condition_table"></a>Condition Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Condition table can be used to modify the selection state of any entry in the <a href="tref_0a91.htm">Feature table</a> based on a conditional expression.</p>
<p>
The Condition table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%>Feature_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Level</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Condition</td>
<td width=40%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Feature_</dt>
<dd>
External key to a Feature entry in the Feature table.
<p>
External key into column one of the Feature table.
</dd>
<dt>
Level</dt>
<dd>
New selection Level to set in the Feature table if Condition evaluates to TRUE.</dd>
<dt>
Condition</dt>
<dd>
If this conditional expression evaluates to TRUE, the Level value in the Feature entry of the Feature table is set to the Level value in this table. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.
</dd>
</dl>
<h4>Remarks</h4>
<p>
If Condition evaluates to True, the corresponding Level value in the Feature table is set to the value specified in the Condition table Level column.</p>
<p>
Using this mechanism, any feature can be permanently disabled (by setting the Level to 0), set to be always installed (by setting the Level to 1), or set to a different install priority (by setting Level to an intermediate value). The Level may be set based on any conditional statement, such as a test for platform, operating system, or a particular property setting.</p>
<p>
This table is referred to when the <a href="aref_22we.htm">CostFinalize action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_control_table"></a>Control Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Control table defines the controls that appear on each dialog.</p>
<p>
The Control table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>Dialog_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Control</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Type</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>X</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Y</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Width</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Height</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Attributes</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Property</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Text</td>
<td width=39%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Control_Next</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Help</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Dialog_</dt>
<dd>
External key to the <a href="tref_51wl.htm">Dialog table</a>, the name of the dialog.
<p>
External key to column one of the Dialog table.
</dd>
<dt>
Control</dt>
<dd>
Name of the control. This name must be unique within a dialog but can be repeated on different dialogs. Combined with the Dialog_ column, they form the primary key to this table.</dd>
<dt>
Type</dt>
<dd>
The type of the control. For a list of supported control types, see <a href="hand_8mrb.htm">Control Overview</a>. The author can specify a custom control type. </dd>
<dt>
X</dt>
<dd>
Horizontal coordinate of the upper-left corner of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Y</dt>
<dd>
Vertical coordinate of the upper-left corner of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Width</dt>
<dd>
Width of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Height</dt>
<dd>
Height of the bounding rectangle of the control.
<p>
Non-negative numbers only.
</dd>
<dt>
Attributes</dt>
<dd>
A 32-bit word that specifies the stylebit flags to be applied to this control. For a list of supported control stylebits, see <a href="href_2z6t.htm#_msi_control_stylebits_list">Control Stylebits List</a>.
<p>
Non-negative numbers only.
</dd>
<dt>
Property</dt>
<dd>
The name of a defined property to be linked to this control. Radio button, listbox, and combobox values are tied into a group by being linked to the same property. This column is required for all active controls and is ignored for others.</dd>
<dt>
Text</dt>
<dd>
A string used to set the initial text contained within a control (if appropriate). If the text is too long to be displayed on the control, the string is truncated. The text string may be blank. This text can contain embedded properties. For the syntax of this string, see the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function. For the <a href="href_7ing.htm">VolumeCostList control</a>, the <a href="href_6omk.htm">ListView control</a>, the <a href="href_09f0.htm">DirectoryList control</a>, and the <a href="href_3w30.htm">SelectionTree control</a>, you can enter short descriptive text. This text will never be seen by the user, but will be read by the screen readers as the description of the given control. This field can also contain other special information specific to the given control type. For details, see the documentation for the specific control type.</dd>
<dt>
Control_Next</dt>
<dd>
The name of another control on the same dialog. The tab order of the controls on the dialog follow this link, and the links must form one cycle. Some controls (for example, static text) can be left out of the cycles completely, in which case this entry may be left blank.
<p>
External key to column two of the Control table.
</dd>
<dt>
Help</dt>
<dd>
The Help strings used with the button. The text is optional. The string is divided into two parts, divided by a separator character (|). The first part of the string is used as ToolTip text (this text is shown by screen readers for controls that contain a picture). The second part is used for context-sensitive Help. The separator character is required even if only one of the two kinds of text is present.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The integer values for x, y, width, and height are in the installer units, not dialog units. An installer unit is equal to one-twelfth the height of the system font. Coordinates for the controls are relative to the billboard.</p>
<p>&nbsp;</p>

<h1><a name="_msi_controlcondition_table"></a>ControlCondition Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ControlCondition table allows the author to specify special actions to be applied to controls based on the value of a property. For example, using this table the author could choose to hide a control based on the VersionNT property.</p>
<p>
The ControlCondition table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%></td>
<td width=41%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=26%>Dialog_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Control_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Action</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Condition</td>
<td width=41%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Dialog_</dt>
<dd>
An external key that, combined with the Control_ key, uniquely identifies a control.
<p>
External key to column one of the <a href="tref_51wl.htm">Dialog table</a>.
</dd>
<dt>
Control_</dt>
<dd>
An external key that, combined with the Dialog_ key, uniquely identifies a control.
<p>
External key to column two of the <a href="tref_6nad.htm">Control table</a>.
</dd>
<dt>
Action</dt>
<dd>
The desired action to be taken on the specified control. 
<p>
The possible actions are shown in the following table.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=28%>Value</th>
<th align=left width=72%>Meaning</th>
</tr>
<tr valign=top>
<td width=28%>Default</td>
<td width=72%>Set control as the default.</td>
</tr>
<tr valign=top>
<td width=28%>Disable</td>
<td width=72%>Disable the control.</td>
</tr>
<tr valign=top>
<td width=28%>Enable</td>
<td width=72%>Enable the control.</td>
</tr>
<tr valign=top>
<td width=28%>Hide</td>
<td width=72%>Hide the control.</td>
</tr>
<tr valign=top>
<td width=28%>Show</td>
<td width=72%>Display the control.</td>
</tr>
</table><br>

</dd>
<dt>
Condition</dt>
<dd>
A standard conditional statement that specifies under which conditions the action should be triggered. This column may not be left blank. If this statement does not evaluate to TRUE, the action does not take place. If it is set to 1, the action is always applied. For information on the conditional syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_controlevent_table"></a>ControlEvent Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ControlEvent table allows the author to specify exactly what should happen when the user interacts with any control within a dialog. For example, a click of a pushbutton can be defined to trigger a transition to another dialog, to exit a dialog sequence, or to begin file installation. </p>
<p>
The ControlEvent table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Dialog_</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Control_</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Event</td>
<td width=44%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Argument</td>
<td width=44%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Condition</td>
<td width=44%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%>Y</td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>Ordering</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Dialog_</dt>
<dd>
An external key that, combined with the Control_ key, uniquely identifies a control.
<p>
External key to column one of the <a href="tref_51wl.htm">Dialog table</a>.
</dd>
<dt>
Control_</dt>
<dd>
An external key that, combined with the Dialog_ key, uniquely identifies a control.
<p>
External key to column two of the <a href="tref_6nad.htm">Control table</a>.
</dd>
<dt>
Event</dt>
<dd>
An identifier that specifies the type of event that should take place when the user interacts with the control specified by Dialog_ and Control_. Any control type can register as a publisher or subscriber of some event. For a list of possible values, see <a href="hand_8mrb.htm">Control Overview</a>. To set a property, put [Property_Name] in this field and the new value in the argument field ({ } for Null).</dd>
<dt>
Argument</dt>
<dd>
A value used as a modifier when triggering a particular event. For example, the argument of the <a href="href_9myc.htm">NewDialog ControlEvent</a> or the <a href="href_0qus.htm">SpawnDialog ControlEvent</a> is the name of the dialog. The argument of the <a href="aref_986m.htm">Install action</a> is a number defining the install level, and so forth.</dd>
<dt>
Condition</dt>
<dd>
A standard conditional statement that specifies under which conditions an event should be triggered. If this statement does not evaluate to TRUE, the event does not take place. May be left blank.</dd>
<dt>
Ordering</dt>
<dd>
An integer used to order several events tied to the same control. May be left blank.
<p>
Non-negative numbers only.

</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_createfolder_table"></a>CreateFolder Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The CreateFolder table contains references to folders that need to be explicitly created for a component. </p>
<p>
The CreateFolder table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Directory_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Component_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Directory_</dt>
<dd>
External key into the <a href="tref_6an9.htm">Directory table</a>.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a>.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
These folders are created when the component is installed. An attempt is made to remove such folders only when the component is uninstalled or moved to run-from-source, not just when the folders become empty. Folders created by the installer but not listed in this table are removed whenever they become empty.</p>
<p>
This table is referred to when the <a href="aref_6p0u.htm">CreateFolders action</a> or the <a href="aref_0pf2.htm">RemoveFolders action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_customaction_table"></a>CustomAction Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The CustomAction table provides the means of integrating custom code and data into the installation process. The code that is executed can be a stream contained within the database, a recently installed file, or an existing executable.</p>
<p>
The CustomAction table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=39%>Column</th>
<th align=left width=31%>Type</th>
<th align=left width=12%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=39%>Action</td>
<td width=31%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=12%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=39%>Type</td>
<td width=31%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=12%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=39%>Source</td>
<td width=31%><a href="tref_6b77.htm#_msi_customsource">CustomSource</a></td>
<td width=12%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=39%>Target</td>
<td width=31%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=12%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of action. The action normally appears in a sequence table unless it is called by other custom actions. If the name matches any built-in action, the custom action is never called.
<p>
Primary table key.
</dd>
<dt>
Type</dt>
<dd>
The numeric custom action type.
<p>
One of icvEnum, as described in <a href="cact_1dbn.htm">Custom Action Types</a>.
</dd>
<dt>
Source</dt>
<dd>
External key into the table containing the source of the code.
<p>
External key, referencing column one of one of the following tables containing the source of the code:

<p class=indent1>
<a href="tref_6an9.htm">Directory table</a> for calling existing executables.</p>

<p class=indent1>
<a href="tref_4n6t.htm">File table</a> for calling executables and DLLs that have just been installed.</p>

<p class=indent1>
<a href="tref_04px.htm">Binary table</a> for calling executables, DLLs, and data stored in the database.</p>

<p class=indent1>
<a href="tref_21d1.htm">Property table</a> for calling executables whose paths are held by a property.</p>
</dd>
<dt>
Target</dt>
<dd>
Execution parameter. 
<p>
The value depends on the type of custom action being performed.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Target contains this value</th>
<th align=left width=52%>When performing this action</th>
</tr>
<tr valign=top>
<td width=48%>Entry point (required)</td>
<td width=52%>Calling a DLL.</td>
</tr>
<tr valign=top>
<td width=48%>Executable name with arguments (required)</td>
<td width=52%>Calling an existing executable.</td>
</tr>
<tr valign=top>
<td width=48%>Command line arguments (optional)</td>
<td width=52%>Calling an executable just installed.</td>
</tr>
<tr valign=top>
<td width=48%>Target file name (required)</td>
<td width=52%>Creating a file from custom data.</td>
</tr>
<tr valign=top>
<td width=48%>Null</td>
<td width=52%>Executing script code.</td>
</tr>
</table><br>

</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_dialog_table"></a>Dialog Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Dialog table contains all the dialogs that appear in the user interface in both full and reduced modes.</p>
<p>
The Dialog table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=28%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=28%></td>
<td width=40%></td>
<td width=14%></td>
<td width=18%></td>
</tr>
<tr valign=top>
<td width=28%>Dialog</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Hcentering</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Vcentering</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Width</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Height</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Attributes</td>
<td width=40%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=28%>Title</td>
<td width=40%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=28%>Control_First</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=28%>Control_Default</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=28%>Control_Cancel</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=18%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Dialog</dt>
<dd>
Primary key, name of the dialog.</dd>
<dt>
Hcentering</dt>
<dd>
Horizontal position of the dialog on a 0-100 scale. 
<p>
Range = 0 to 100 (0 is the left edge of the screen, 100 is the right edge).
</dd>
<dt>
Vcentering</dt>
<dd>
Vertical position of the dialog on a 0-100 scale. 
<p>
Range = 0 to 100. (0 is the top of the screen, 100 is the bottom).
</dd>
<dt>
Width</dt>
<dd>
Width of the bounding rectangle of the dialog.
<p>
Non-negative numbers only.
</dd>
<dt>
Height</dt>
<dd>
Height of the bounding rectangle of the dialog.
<p>
Non-negative numbers only.
</dd>
<dt>
Attributes</dt>
<dd>
A 32-bit word that specifies the attribute flags to be applied to this dialog. 
<p>
Non-negative numbers only. For a list of options, see <a href="href_2z6t.htm#_msi_dialog_stylebits_list">Dialog Stylebits List</a>.
</dd>
<dt>
Title</dt>
<dd>
A text string specifying the title to be displayed in the title bar of the dialog window. </dd>
<dt>
Control_First</dt>
<dd>
An external key that, combined with the Dialog column, forms the primary key of the <a href="tref_6nad.htm">Control table</a>. This defines the control that has the focus when the dialog is created. This column is ignored on the Error dialog.
<p>
External key to column two of the Control table.

<p>
For compatibility with screen readers, when authoring a dialog with an Edit, PathEdit, ListView, ComboBox or VolumeSelectCombo control as the first active control, you must make the text field belonging to the edit field the first active control in this column. Since static text can not take focus, when the dialog is created the edit field has the focus initially as intended   but doing this ensures that screen readers show the correct information.
</dd>
<dt>
Control_Default</dt>
<dd>
An external key that, combined with the Dialog entry, forms the primary key of the Control table. This defines the default control (that is, hitting the Return key is equivalent to clicking this control). If this column is left blank, no default control is defined. This column is ignored on the Error dialog.
<p>
External key to column two of the Control table.
</dd>
<dt>
Control_Cancel</dt>
<dd>
An external key that, combined with the Dialog entry, forms the primary key of the Control table. This defines the cancel control (that is, hitting the Esc key or clicking the Close icon on the dialog is equivalent to clicking this control). If this column is left blank, no cancel control is defined. This column is ignored on the Error dialog.
<p>
External key to column two of the Control table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The integer values for width and height are in the installer units, not dialog units. An installer unit is equal to one-twelfth the height of the system font.</p>
<p>
<b>Wizard Dialogs</b></p>
<p>
The two centering values are ignored for subsequent dialogs in a wizard sequence (that is, those created by a <a href="href_9myc.htm">NewDialog ControlEvent</a>). Subsequent dialogs display in the same position as the previous dialog, as defined by the author, or as positioned by the user.</p>
<p>&nbsp;</p>

<h1><a name="_msi_directory_table"></a>Directory Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Directory table represents the directory layout for the product. Each row of the table indicates a directory both at the source and the target.</p>
<p>
The Directory table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%></td>
<td width=37%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=31%>Directory</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Directory_Parent</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>DefaultDir</td>
<td width=37%><a href="tref_6b77.htm#_msi_defaultdir">DefaultDir</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Directory</dt>
<dd>
The Directory column contains an unique identifier for a directory or directory path. This column can contain the full path to a target directory or a property set to the full path of a target directory. If this column contains a property which is not set, then the target directory takes the name listed in the DefaultDir column and has the parent directory given in the Directory_Parent column. 
<p>
If the Directory_Parent column is Null or equal to the value of the Directory column, then the Directory column represents a root target directory of the installation.
</dd>
<dt>
Directory_Parent</dt>
<dd>
This column is a reference to the directory's parent directory. A record that has a Directory_Parent column equal to Null or equal to the Directory column represents a root directory. To resolve the full path of the parent directory, use the reference in the Directory_Parent column as an external key into the Directory column. For example, if a folder has a parent directory named PDIR, the parent directory of PDIR is given in the Directory_Parent column of the row with PDIR in the Directory column.</dd>
<dt>
DefaultDir</dt>
<dd>
The DefaultDir column contains the directory's name under the parent directory. By default, this is the name of both the target and source directories. To specify different source and target directory names, separate the target and source names with a colon as follows: [targetname]:[sourcename].
<p>
If the value of the Directory_Parent column is Null or equal to the Directory column, then the DefaultDir column is the name of a root source directory. 

<p>
For a non-root source directory, a period (.) entered in the DefaultDir column indicates that the directory should be located in its parent directory without a subdirectory.

<p>
The directory names in this column may be formatted as short filename | long filename pairs.

</dd>
</dl>
<h4>Remarks</h4>
<p>
Each record in the table represents a directory in both the source and the destination images. Every Directory table must have a root entry with a Directory column value equal to the <a href="pref_73ax.htm">TARGETDIR property</a>.</p>
<p>
During an ADMIN install the resulting admin image should resemble the source. To copy the admin image into the root directory named TARGETDIR, use the source directory names when resolving the target directories.</p>
<p>
Directory resolution is performed during the <a href="aref_22we.htm">CostFinalize action</a> and is done as follows:</p>
<p>
<b>Root Destination Directories</b></p>
<p>
Root directories entries are those with a Null Directory_Parent value or a Directory_Parent value identical to the Directory value. The value in the Directory column is interpreted as the name of a property defining the location of the destination directory. If the property is defined, the destination directory is resolved to the property's value. If the property is undefined, the ROOTDRIVE property is used instead to resolve the path.</p>
<p>
<b>Root Source Directories</b></p>
<p>
The value of the DefaultDir column for root entries is interpreted as the name of a property defining the source location of this directory This property must be defined or an error occurs. This is typically the <a href="pref_6uwp.htm">SOURCEDIR property</a>.</p>
<p>
<b>Non-root Destination Directories</b></p>
<p>
The Directory value for a non-root directory is also interpreted as the name of a property defining the location of the destination. If the property is defined, the destination directory is resolved to the property's value. If the property is not defined, the destination directory is resolved to a subdirectory beneath the resolved destination directory for the Directory_Parent entry. The DefaultDir value defines the name of the subdirectory.</p>
<p>
<b>Non-root Source Directories</b></p>
<p>
The source directory for a non-root directory is resolved to a subdirectory of the resolved source directory for the Directory_Parent entry. Again, the DefaultDir value defines the name of the subdirectory.</p>
<p>
<b>Short or Long File Names</b></p>
<p>
When resolving destination directories, the short file names specified in the DefaultDir column are used if either the SHORTFILENAMES property is set or the volume the directory is located on does not support long file names. Otherwise, the long file name is used.</p>
<p>
For more information about the Directory table, including samples, see <a href="novr_3wth.htm">Using the Directory Table</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_drlocator_table"></a>DrLocator Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The DrLocator table holds the information needed to find a file or directory by searching the directory tree.</p>
<p>
The DrLocator table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%></td>
<td width=38%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=30%>Signature_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Parent</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Path</td>
<td width=38%><a href="tref_6b77.htm#_msi_anypath">AnyPath</a></td>
<td width=13%>Y</td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Depth</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Signature_</dt>
<dd>
The Signature_ represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>. If the key is absent from the Signature table, the search is assumed to be for the presence of a directory pointed to by the DrLocator table.
<p>
External key to column one of the Signature table.
</dd>
<dt>
Parent</dt>
<dd>
The parent directory signature. This is a key into one of the following tables: <a href="tref_91wl.htm">RegLocator table</a>, the <a href="tref_00o5.htm">IniLocator table</a>, the <a href="tref_771h.htm">CompLocator table</a>, or the DrLocator table. If it is Null and the Path column does not expand to a full path, all the fixed drives of the user system are searched using the Path.</dd>
<dt>
Path</dt>
<dd>
The path on the user system. This is a either a subpath below the value of the Parent or a full path. The path may contain properties enclosed within square brackets (<code>[ ]</code>) that are expanded.</dd>
<dt>
Depth</dt>
<dd>
The depth below the path to which the Signature_ is recursively searched. If absent, the depth is assumed to be zero.
<p>
Non-negative numbers only.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table's columns are generally not localized. If an author decides to search for products in multiple languages, then there can be a separate entry included in the table for each language.</p>
<p>&nbsp;</p>

<h1><a name="_msi_duplicatefile_table"></a>DuplicateFile Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The DuplicateFile table contains a list of files that are to be duplicated, either to a different directory than the original file or to the same directory but with a different name. The original file must be a file installed by the <a href="aref_3hym.htm">InstallFiles action</a>. </p>
<p>
The DuplicateFile table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>FileKey</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>File_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>DestName</td>
<td width=38%><a href="tref_6b77.htm#_msi_filename">Filename</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>DestFolder</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
FileKey</dt>
<dd>
Primary key, non-localized token, used to uniquely identify a particular DuplicateFile record.</dd>
<dt>
Component_</dt>
<dd>
Foreign key referencing an entry in the <a href="tref_09np.htm">Component table</a>. If this component is not selected for installation or removal, no action is taken on the associated DuplicateFile entry.
<p>
External key to column one of the Component table.
</dd>
<dt>
File_</dt>
<dd>
Foreign key referencing an entry in the <a href="tref_4n6t.htm">File table</a> representing the original file to be duplicated.</dd>
<dt>
DestName</dt>
<dd>
Name to be given to the duplicate file. If blank, the destination file is given the same name as the original file</dd>
<dt>
DestFolder</dt>
<dd>
Name of a property whose value is the full path where the duplicate file is to be copied. If this directory is the same as the directory containing the original file and the name for the proposed duplicate file is the same as the original file, no action takes place.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The table is processed by the <a href="aref_7yr2.htm">DuplicateFiles action</a> and the <a href="aref_3tpq.htm">RemoveDuplicateFiles action</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_environment_table"></a>Environment Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Environment table is used to set the values of environment variables.</p>
<p>
The Environment table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Environment</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Name</td>
<td width=40%><a href="tref_6b77.htm#_msi_filename">Filename</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Value</td>
<td width=40%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=27%>Component_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Environment</dt>
<dd>
This is the primary key of the table and is a non-localized token.</dd>
<dt>
Name</dt>
<dd>
This column is the name of the environment variable. The key values will be written or removed depending upon which of the characters in the following table are prefixed to the name.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=32%>Prefix</th>
<th align=left width=68%>Meaning</th>
</tr>
<tr valign=top>
<td width=32%>=</td>
<td width=68%>The name/value is to be created when installed.</td>
</tr>
<tr valign=top>
<td width=32%>+</td>
<td width=68%>The name/value is to be created, if absent, when installed.</td>
</tr>
<tr valign=top>
<td width=32%>-</td>
<td width=68%>The name/value is to be deleted, if present, when the component is uninstalled.</td>
</tr>
<tr valign=top>
<td width=32%>=-</td>
<td width=68%>The value is set on install and removed on uninstall. This is the usual behavior.</td>
</tr>
<tr valign=top>
<td width=32%>=+</td>
<td width=68%>This is not a valid prefix</td>
</tr>
<tr valign=top>
<td width=32%>*</td>
<td width=68%>The name refers to a system environment variable and by default the value will be written to the user's environment. This prefix is used with Windows NT. </td>
</tr>
</table><br>


<p>
If the Value field in the table includes a [~], then the prefix characters apply to only the specified portion of the string. The use of [~] is described below in the Value column section.

<p>
The environment variable is removed if the Value field of the table is blank. Therefore, with a blank in the Value field, an [=] prefix deletes the environment variable on install and a [-] prefix deletes any current values on uninstall.
</dd>
<dt>
Value</dt>
<dd>
This column contains the value that is to be set as a formatted string. The contents of this field are modified as follows by using the character [~].
<p>
If [~] precedes the string, then the string will be attached at the end of the existing value.

<p>
If [~] follows the end of the string, then the string will be inserted at the beginning of the existing value.

<p>
If no [~] is present, then the string represents the entire value to be set or deleted.

<p>
If the Value field is blank, then the variable will be removed.

<p>
The character adjacent to the [~] in a preceding or appending value acts as a delimiter and separates one value from the next. For example, to add a value to the end of a semi-colon delimited list use "[~];new value".
</dd>
<dt>
Component_</dt>
<dd>
External key to column one of the <a href="tref_09np.htm">Component table</a>. This column specifies the component whose key file provides the extension server.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_error_table"></a>Error Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Error table is used to look up error message formatting templates when processing errors with an error code set, but without a formatting template set (this is the normal situation). </p>
<p>
The Error table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Error</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Message</td>
<td width=40%><a href="tref_6b77.htm#_msi_template">Template</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Error</dt>
<dd>
The integer error number, obtained from header file IError(...) macros.
<p>
Non-negative numbers only.
</dd>
<dt>
Message</dt>
<dd>
Error formatting template. This table is initially generated by the build process to contain the debug format templates.
<p>
The following table lists reserved messages.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=32%>Number</th>
<th align=left width=68%>Description</th>
</tr>
<tr valign=top>
<td width=32%>0 (imsgInfo)</td>
<td width=68%>Header for log-only messages, for example, "Info [1]. "</td>
</tr>
<tr valign=top>
<td width=32%>1 (imsgWarning)</td>
<td width=68%>Header for warning messages, for example, "Warning [1]."</td>
</tr>
<tr valign=top>
<td width=32%>2 (imsgError)</td>
<td width=68%>Header for error messages, for example, "Error [1]."</td>
</tr>
<tr valign=top>
<td width=32%>3 (imsgNotice)</td>
<td width=68%>Header for notifications (log-only if log enabled), for example, "Notice [1]."</td>
</tr>
<tr valign=top>
<td width=32%>4 (imsgActionStart)</td>
<td width=68%>Format template for action start message, for example, "Action: [1]. [2]"</td>
</tr>
<tr valign=top>
<td width=32%>5 (imsgDebugError)</td>
<td width=68%>Format template for debug error code in final build.</td>
</tr>
<tr valign=top>
<td width=32%>6 (imsgDefaultError)</td>
<td width=68%>Default format template if the error is not in the Error table.</td>
</tr>
<tr valign=top>
<td width=32%>7 (imsgLogHeader)</td>
<td width=68%>Log header line (printf template for date/time).</td>
</tr>
<tr valign=top>
<td width=32%>8 (imsgLogTrailer)</td>
<td width=68%>Log trailer line (printf template for date/time).</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Remarks</h4>
<p>
The template does not include formatting for the error number in field 1. When processing the error, the installer attaches a header prefix to the template depending on the message type as described in the previous table. These headers are also stored in the Error table.</p>
<p>&nbsp;</p>

<h1><a name="_msi_eventmapping_table"></a>EventMapping Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The EventMapping table lists the controls that subscribe to some event and lists the attribute to be changed when the event is published. </p>
<p>
The EventMapping table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Dialog_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Control_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Event</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Attribute</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Dialog_</dt>
<dd>
An external key that, combined with the Control_ key, uniquely identifies a control.
<p>
External key to column one of the <a href="tref_51wl.htm">Dialog table</a>.
</dd>
<dt>
Control_</dt>
<dd>
An external key that, combined with the Dialog_ key, uniquely identifies a control.
<p>
External key to column two of the <a href="tref_6nad.htm">Control table</a>.
</dd>
<dt>
Event</dt>
<dd>
An identifier that specifies the type of the event that the control subscribes to.</dd>
<dt>
Attribute</dt>
<dd>
The name of the control attribute that is set when this event is received. The argument of the event is passed as the argument of the Attribute call to change this attribute of the control. This column may be left blank if no attribute of the control should be changed by the publisher; in this case the publisher can still enable, disable, hide, or unhide the control.
</dd>
</dl>
<h4>Remarks</h4>
<p>
More than one control on a dialog can be specified as a subscriber to the same event.</p>
<p>&nbsp;</p>

<h1><a name="_msi_extension_table"></a>Extension Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Extension table contains file extension servers information that must be generated as a part of the product advertisement. Each row generates a set of registry keys and values.</p>
<p>
The Extension table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=35%>Column</th>
<th align=left width=34%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=35%>Extension</td>
<td width=34%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=35%>ProgId_</td>
<td width=34%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=35%>ShellNew</td>
<td width=34%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=35%>ShellNewValue</td>
<td width=34%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=35%>Feature_</td>
<td width=34%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=35%>Component_</td>
<td width=34%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Extension</dt>
<dd>
The extension associated with the table row. The extension can be up to 255 characters.</dd>
<dt>
ProgId_</dt>
<dd>
Program ID associated with this extension. If present, the ShellNew key is created under this key   otherwise it is placed directly under the extension key. Foreign key into the <a href="tref_4x5x.htm">ProgId table</a>.</dd>
<dt>
ShellNew</dt>
<dd>
Subkey for the type of ShellNew Data: FileName, Command, Data, or NullFile.</dd>
<dt>
ShellNewValue</dt>
<dd>
Value written for ShellNew. May reference Feature/Component.</dd>
<dt>
Feature_</dt>
<dd>
External key into the <a href="tref_0a91.htm">Feature table</a> specifying the feature that provides the extension server.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> specifying the component whose key file provides the extension server.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_1epa.htm">RegisterExtensionInfo action</a> or the <a href="aref_738u.htm">UnRegisterExtensionInfo action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_feature_table"></a>Feature Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Feature table defines the logical tree structure of features. </p>
<p>
The Feature table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=36%>Column</th>
<th align=left width=33%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=36%>Feature</td>
<td width=33%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=36%>Feature_Parent</td>
<td width=33%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=36%>Title</td>
<td width=33%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=36%>Description</td>
<td width=33%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=36%>Display</td>
<td width=33%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=36%>Level</td>
<td width=33%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=36%>Directory_</td>
<td width=33%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=36%>Attributes</td>
<td width=33%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Feature</dt>
<dd>
Primary key used to identify a particular feature record.
<p>
Primary table key.
</dd>
<dt>
Feature_Parent</dt>
<dd>
Optional key of a parent record in the same table. If the parent feature is not selected, this feature is not installed. 
<p>
Key pointing to the Feature column of this table. Null indicates that this feature has no parent (root item). The Feature_Parent column must not equal the Feature column of the same record (that is, an item cannot be its own parent).
</dd>
<dt>
Title</dt>
<dd>
Short text identifying a visible feature item.</dd>
<dt>
Description</dt>
<dd>
Longer descriptive text describing a visible feature item.</dd>
<dt>
Display</dt>
<dd>
Numeric sort order, used to specify the order in which the feature is to be displayed in the user interface. The value also determines if the feature is initially displayed expanded or collapsed. 
<p>
If the value is Null or zero, the record is not displayed. If the value is odd, the feature node is expanded initially. If the value is even, the feature node is collapsed initially.
</dd>
<dt>
Level</dt>
<dd>
The install level at which the entry is initially selected. Processing the <a href="tref_83qd.htm">Condition table</a> can modify the Level value. For more details, see Install Level in the Remarks section that follows.
<p>
An install level of zero disables the item and prevents it from being displayed.
</dd>
<dt>
Directory_</dt>
<dd>
The Directory column contains the name of a directory that can be configured by a <a href="hand_9llz.htm">Selection Dialog</a>. The Browse button becomes  when the column is non-null, and when the particular feature is selected in the user interface. The <a href="prop_1xyr.htm">properties</a> used in this column must be public and have an identifier consisting entirely of uppercase letters. This column is a key into the <a href="tref_6an9.htm">Directory table</a> and any of the directories indicated to be configurable here will also belong to that table. </dd>
<dt>
Attributes</dt>
<dd>
Remote execution option.
<p>
The lowest two bits indicate the favored state of the feature. The following table lists valid values for these two bits.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=30%>This value</th>
<th align=left width=70%>Means this feature will be installed</th>
</tr>
<tr valign=top>
<td width=30%>0 (ifrsFavorLocal)</td>
<td width=70%>Locally, if possible.</td>
</tr>
<tr valign=top>
<td width=30%>1 (ifrsFavorSource)</td>
<td width=70%>To run from the source, if possible.</td>
</tr>
<tr valign=top>
<td width=30%>2 (ifrsFavorParent)</td>
<td width=70%>Using the remote execution option of the parent feature. This is not allowed for parent features.</td>
</tr>
</table><br>

</dd>
</dl>
<p>
The rest of the significant bits are bit flags.
<ul>
<li>
The 3rd bit is the ifrsFavorAdvertise bit.</li>
<li>
The 4th bit is the ifrsDisallowAdvertise bit. The ifrsFavorAdvertise and the ifrsDisallowAdvertise bits cannot both be set for a particular feature.</li>
<li>
The 5th bit is the ifrsUIDisallowAbsent bit.</li>
</ul>
<p>
These bits work together in the following manner.
<ol>
<li>
If the application has not already been installed by the installer and if no feature state request has been made via any of the following properties: <a href="pref_3dvd.htm">ADDLOCAL</a>, <a href="pref_7g1l.htm">ADDSOURCE</a>, <a href="pref_7yex.htm">ADDDEFAULT</a>, <a href="pref_3htl.htm">COMPADDLOCAL</a>, <a href="pref_4gvt.htm">COMPADDSOURCE</a>, <a href="pref_89yx.htm">FILEADDLOCAL</a>, <a href="pref_0id5.htm">FILEADDSOURCE</a>, <a href="pref_8ho9.htm">REMOVE</a>, <a href="pref_19x5.htm">REINSTALL</a>, or <a href="pref_6k8p.htm">ADVERTISE</a>, then:<ul>
<li>
If the feature install level is greater than or equal to the current install level, or is 0, then the default state is NULL (i.e. no change).</li>
<li>
Otherwise, if the ifrsFavorAdvertise bit is set, its default state is set to Advertise.</li>
<li>
The lower 2 bits determine the default state.</li>
</ul>
</li>
<li>
If a feature is to be installed to the authored default (the ADDDEFAULT property has the feature as part of its value list), the ifrsFavorAdvertise bit is always ignored. The state is determined by the lower 2 bits.</li>
<li>
If a feature is to be installed to the Advertise state via the ADVERTISE property, and if the ifrsDisallowAdvertise bit is not set, the state is set to Advertise. Otherwise, the state is determined by the lower 2 bits.</li>
<li>
If a feature is to be installed to the Advertise state and its parent must be installed, the Advertise state is preferred for the parent unless ifrsDisallowAdvertise bit is set for the parent   in which case the state (of the parent) is determined by the lower 2 bits.</li>
<li>
If a feature is to be installed to the Advertise state, the Advertise state for the children is preferred unless ifrsDisallowAdvertise bit is set for the child   in which case the state (of the child) is set to Absent.</li>
<li>
The Advertise state is relevant only to features and not to the components of the features. Hence feature state transitions to and from the Advertise state are to be treated as transitions to and from the Absent state for the constituent components.</li>
<li>
The user interface does not display the option to change to the Absent or the Advertise state if the corresponding ifrsUIDisallowAbsent bit or ifrsDisallowAdvertise bit is set for that feature.</li>
</ol>
<p>
If this column is left blank, the value defaults to zero (ifrsFavorLocal). For more information about Attributes options, see Attributes Column in the Remarks section that follows. For more information on how features are selected for installation, see <a href="vref_84xl.htm">FeatureRequestState property</a>.</p>
<h4>Remarks</h4>
<p>
Several additional temporary columns are added to this table when it is loaded into memory for computations used by costing and user interface selection.</p>
<p>
<b>Features and Components</b></p>
<p>
A feature is a distinct subset of a product consisting of one or more components. Each component is defined in the <a href="tref_09np.htm">Component table</a>, and the link between a feature and its components is defined in the <a href="tref_52hx.htm">FeatureComponents table</a>.</p>
<p>
Any component can be shared between two or more features. If two or more features refer to the same component, that component is selected for installation if any of the associated features are selected. For more information about shared components, see the Attributes Column that follows.</p>
<p>
<b>Install Level</b></p>
<p>
For any installation, there is a defined Install Level, which is an integral value from 1 to 32,767. The initial value is determined by the <a href="pref_9bzt.htm">InstallLevel property</a>, which is set in the <a href="tref_21d1.htm">Property table</a>.</p>
<p>
A feature is installed only if the feature Level value is less than or equal to the current Install Level. Once the installation is initialized, the installer user interface could be authored to give the user the opportunity to modify the Install Level of any feature in the <a href="#_msi_feature_table">Feature table</a>. For example, the author could define Install Level values that represent specific installation options, such as Complete, Typical, or Minimum, and then create a dialog that allows the user to select one of these states. Depending on the state the user selects, the dialog would set the InstallLevel property to the corresponding value. If the author assigns Typical a level of 100 and the user selects Typical, only those features with a Level of 100 or less are installed. In addition, the Custom option could lead to another dialog containing a Selection Tree control. The Selection Tree would then allow the user to individually change whether each feature is installed.</p>
<p>
<b>Attributes Column</b></p>
<p>
If a feature is marked as ifrsFavorLocal and this feature is to be installed, all components that are related to this feature (and are not marked for source install) are installed locally. Those components marked as irsSourceOnly in the <a href="tref_09np.htm">Component table</a> are still installed to run from the source CD/server. Similarly, the components of features marked ifrsFavorSource are installed to run from the source CD/server (unless marked to be installed locally). A component (not marked irsSourceOnly) that is shared among two or more features is installed locally if at least one of those features is marked ifrsFavorLocal, even if the other features are marked ifrsFavorSource.</p>
<p>&nbsp;</p>

<h1><a name="_msi_featurecomponents_table"></a>FeatureComponents Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The FeatureComponents table defines the relationship between features and components. Specifically, for each feature, this table lists all the components that make up a feature. </p>
<p>
The FeatureComponents table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%>Feature_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Component_</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Feature_</dt>
<dd>
External key into the Feature<a href="tref_0a91.htm"> table</a>.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a>.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
Components can be shared by two or more features (that is, the same component can be referred to by more than one feature).</p>
<p>
This table is referred to when the <a href="aref_8bou.htm">PublishFeatures action</a> or the <a href="aref_6ywe.htm">UnpublishFeatures action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_file_table"></a>File Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The File table contains the complete list of source files with their various attributes, ordered by a unique, non-localized identifier. Files can be stored on the source media either as individual files, or compressed within a cabinet file.</p>
<p>
The File table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=34%>Column</th>
<th align=left width=35%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=34%>File</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>Component_</td>
<td width=35%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>FileName</td>
<td width=35%><a href="tref_6b77.htm#_msi_filename">Filename</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=34%>FileSize</td>
<td width=35%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Version</td>
<td width=35%><a href="tref_6b77.htm#_msi_version">Version</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Language</td>
<td width=35%><a href="tref_6b77.htm#_msi_language">Language</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Attributes</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=34%>Sequence</td>
<td width=35%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=18%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File</dt>
<dd>
A non-localized token that matches a file identifier in the cabinet. For uncompressed files, this field is ignored.</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> that references the Component that controls the file.
<p>
External key to column one of the Component table.
</dd>
<dt>
FileName</dt>
<dd>
File name used for installation. The name may be localized. This may be formatted as a short file name | long file name pair.</dd>
<dt>
FileSize</dt>
<dd>
Size of the file in bytes.
<p>
Non-negative value only.
</dd>
<dt>
Version</dt>
<dd>
For versioned files, this is the version string. For non-versioned files, this is blank.
<p>
The Version field can also be set to contain the primary key of another record in the same table, producing a Companion File reference. In this case the version column is an external key to column one of the <a href="#_msi_file_table">File table</a>. See the remarks section for more information.
</dd>
<dt>
Language</dt>
<dd>
List of decimal language IDs, separated by commas.</dd>
<dt>
Attributes </dt>
<dd>
Integer containing bit flags representing file attributes.
<p>
The following table shows the definition of the bit field. 

<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Bit position</th>
<th align=left width=33%>Decimal equivalent</th>
<th align=left colspan=2 width=38%>Description</th>
</tr>
<tr valign=top>
<td width=29%>0</td>
<td colspan=2 width=33%>1</td>
<td width=38%>Read-Only </td>
</tr>
<tr valign=top>
<td width=29%>1</td>
<td colspan=2 width=33%>2</td>
<td width=38%>Hidden </td>
</tr>
<tr valign=top>
<td width=29%>2</td>
<td colspan=2 width=33%>4</td>
<td width=38%>System </td>
</tr>
<tr valign=top>
<td width=29%>8</td>
<td colspan=2 width=33%>256</td>
<td width=38%>Split - the file is split between two or more compression cabinets</td>
</tr>
<tr valign=top>
<td width=29%>9</td>
<td colspan=2 width=33%>512</td>
<td width=38%>Vital - this file is vital for the proper operation of the component to which it belongs</td>
</tr>
<tr valign=top>
<td width=29%>10</td>
<td colspan=2 width=33%>1024</td>
<td width=38%>ValidCheckSum</td>
</tr>
<tr valign=top>
<td width=29%>13</td>
<td colspan=2 width=33%>8192</td>
<td width=38%>Uncompressed - the file is uncompressed on the source media</td>
</tr>
</table><br>


<p>
If the "Vital" bit within the Attributes column is set, and if the component to which the file belongs is selected for installation, then the installer must be able to install this file for the installation to be completed successfully. If the installer is unable to install the file for some reason (for example, if the source file cannot be located within the source image), then an error dialog will appear with the options "Retry" or "Cancel". For a file that does not have the "Vital" bit set, the options in case of an install error will be "Abort", "Retry", and "Ignore" (that is, the user will have the option to complete the install successfully without installing that file). 

<p>
The "ValidCheckSum" bit within the Attributes column should be set for every executable file in the installation that has a valid checksum stored in the Portable Executable (PE) file header. Only those files that have this bit set will ever be verified for valid checksum during a reinstall (see the REINSTALLMODE property for more information). 
</dd>
<dt>
Sequence</dt>
<dd>
Sequence position of this file on the media images. This order must correspond to the order of the files in the cabinet if the files are compressed.
<p>
The sequence numbers in the Sequence column are used to specify both the order of installation for files and the source media upon which the file is located (in conjunction with the <a href="tref_4mlh.htm">Media table</a>). For example, suppose a file has a sequence number of 92. To determine the source disk this file resides on, look in the Media table for the entry with the smallest Last Sequence value that is larger than 92.

<p>
Although compressed files are assigned internal sequence numbers within cabinets, those absolute numbers do not need to match the sequence numbers within the File table. It is, however, important that the sequence of files in the File table be identical to the sequence of the files within the cabinets.

<p>
For files that aren't compressed, the sequence numbers need not be unique. For instance, if all your files are uncompressed, and all reside on one disk, you could give all the files the same sequence number.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The table is initially generated from the file list, but if cabinet compression is used, the table is regenerated from the output of the compression engine.</p>
<p>
For uncompressed files, the File column is ignored, and the FileName column is used for both the source and destination file name. You must set the Uncompressed bit of the Attributes column for any file that is not compressed in a cabinet.</p>
<p>
This table is referred to when the <a href="aref_3hym.htm">InstallFiles action</a>, <a href="aref_4fxq.htm">ProcessComponents action</a>, <a href="aref_2f8u.htm">FileCost action</a>, <a href="aref_9xny.htm">RemoveFiles action</a>, <a href="aref_2er2.htm">UpdateResources action</a>, <a href="aref_2tv2.htm">RegisterFonts action</a>, or <a href="aref_6wmm.htm">UnregisterFonts action</a> is executed.</p>
<p>
<b>Companion Files</b></p>
<p>
If the Version column contains the primary key of another record in the File table, a Companion File reference is produced with the referencing record termed the companion and the record being referred to termed the companion parent. In this situation, the installation state of the companion file is dependent not on its own file versioning information, but on that of its companion parent. For example, if a companion parent file is going to be installed over an existing, older version of the file, the companion file is also installed regardless of the version of an existing file (if any).</p>
<p>
Only certain combinations of values in the Version column and the Language column are valid. The following table summarizes the possibilities.</p>
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=16%>Version</th>
<th align=left width=27%>Language</th>
<th align=left width=57%>Comment</th>
</tr>
<tr valign=top>
<td width=16%>1.2.3.4</td>
<td width=27%>1033</td>
<td width=57%>Valid   version and language.</td>
</tr>
<tr valign=top>
<td width=16%>1.2.3.4</td>
<td width=27%>(Null)</td>
<td width=57%>Invalid   version but no language.</td>
</tr>
<tr valign=top>
<td width=16%>1.2.3.4</td>
<td width=27%>0</td>
<td width=57%>Valid   version and language are neutral.</td>
</tr>
<tr valign=top>
<td width=16%>Testdb</td>
<td width=27%>(Null) </td>
<td width=57%>Valid   companioned file but no language associated with it.</td>
</tr>
<tr valign=top>
<td width=16%>Testdb</td>
<td width=27%>1033    </td>
<td width=57%>Valid   companioned file and language.</td>
</tr>
<tr valign=top>
<td width=16%>(Null)</td>
<td width=27%>1033  </td>
<td width=57%>Valid   no version, but has a language associated with it (that is, typelib, helpfile).</td>
</tr>
<tr valign=top>
<td width=16%>Testdb</td>
<td width=27%>1033</td>
<td width=57%>Valid.</td>
</tr>
</table><br>
<p>&nbsp;</p>

<h1><a name="_msi_font_table"></a>Font Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Font table contains the information for registering font files with the system. </p>
<p>
The Font table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%>File_</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>FontTitle</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File_</dt>
<dd>
External key into the <a href="tref_4n6t.htm">File table</a> entry for the font file.</dd>
<dt>
FontTitle</dt>
<dd>
Font name.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_2tv2.htm">RegisterFonts action</a> or the <a href="aref_6wmm.htm">UnregisterFonts action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_icon_table"></a>Icon Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
This table contains the icon files. Each icon from the table is copied to a file as a part of product advertisement to be used for advertised shortcuts and OLE servers.</p>
<p>
The Icon table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%>Name</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Data</td>
<td width=39%><a href="tref_6b77.htm#_msi_binary">Binary</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Name</dt>
<dd>
Name of the icon file.</dd>
<dt>
Data</dt>
<dd>
The binary icon data in PE (.dll or .exe) or icon (.ico) format.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_10dq.htm">PublishProduct action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_inifile_table"></a>IniFile Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The IniFile table contains the .ini information that the application needs to set in an .ini file. </p>
<p>
The IniFile table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%>IniFile</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>FileName</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Directory_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Section</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Key</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Value</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Action</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Component_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
IniFile</dt>
<dd>
The key for this table.</dd>
<dt>
FileName</dt>
<dd>
The name of the .ini file in which to write the information.</dd>
<dt>
Directory_</dt>
<dd>
External key into the <a href="tref_6an9.htm">Directory table</a> indicating the directory in which the .ini file is located.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Section</dt>
<dd>
The .ini file section.</dd>
<dt>
Key</dt>
<dd>
The .ini file key within the section.</dd>
<dt>
Value</dt>
<dd>
The value to be written.</dd>
<dt>
Action</dt>
<dd>
The type of modification to be made. 
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>This value</th>
<th align=left width=52%>Indicates this action</th>
</tr>
<tr valign=top>
<td width=48%>0</td>
<td width=52%>Creates or updates a .ini entry.</td>
</tr>
<tr valign=top>
<td width=48%>1</td>
<td width=52%>Creates a .ini entry only if the entry does not already exist.</td>
</tr>
<tr valign=top>
<td width=48%>3</td>
<td width=52%>Creates a new entry or appends a new comma-separated value to an existing entry.</td>
</tr>
</table><br>

</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> referencing the component that controls the installation of the .ini value.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The .ini file information is written out when the corresponding component has been selected to be installed, either locally or run from source.</p>
<p>
This table is referred to when the <a href="aref_8432.htm">WriteIniValues action</a> or the <a href="aref_4tv2.htm">RemoveIniValues action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_inilocator_table"></a>IniLocator Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The IniLocator table holds the information needed to find a file or directory using a .ini file. The .ini file must be present in the default Microsoft  Windows  directory.</p>
<p>
The IniLocator table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%></td>
<td width=41%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=26%>Signature_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>FileName</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Section</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Key</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Field</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Type</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Signature_</dt>
<dd>
The Signature_ represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>. If the key is absent from the Signature table, the search is assumed to be for the presence of a directory pointed to by the IniLocator table.
<p>
External key to column one of the Signature table.
</dd>
<dt>
FileName</dt>
<dd>
The .ini file name.</dd>
<dt>
Section</dt>
<dd>
Section name within the .ini file.</dd>
<dt>
Key</dt>
<dd>
Key value within the section.</dd>
<dt>
Field</dt>
<dd>
The field in the .ini line. If Field is Null or 0, the entire line is read.
<p>
Non-negative numbers only.
</dd>
<dt>
Type</dt>
<dd>
A Boolean value that determines if the .ini value read is a file name or a directory location.
<p>
If absent, Type is assumed to be 1, denoting a file name search.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=22%>Value</th>
<th align=left width=78%>Meaning</th>
</tr>
<tr valign=top>
<td width=22%>0</td>
<td width=78%>Directory</td>
</tr>
<tr valign=top>
<td width=22%>1</td>
<td width=78%>File name</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table's columns are generally not localized. If an author decides to search for products in multiple languages, then there can be a separate entry included in the table for each language.</p>
<p>
Associated localized text for progress display or logging is specified in the <a href="tref_7het.htm">ActionText table</a>.</p>
<p>
For an example of a sequence table, see <a href="novr_3mqt.htm">Using a Sequence Table</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_installexecutesequence_table"></a>InstallExecuteSequence Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The InstallExecuteSequence table lists actions that are executed when the top-level <a href="aref_986m.htm">INSTALL action</a> is executed. </p>
<p>
Actions in the install sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and any exit dialogs, are located in the <a href="tref_1git.htm">InstallUISequence table</a>. All actions from the InstallValidate through the end of the install sequence are in the InstallExecuteSequence table. Because the InstallExecuteSequence table needs to stand alone, it has any necessary initialization actions such as LaunchConditions, CostInitialize, FileCost, and CostFinalize.</p>
<p>
The InstallExecuteSequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%>Action</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Condition</td>
<td width=37%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>Sequence</td>
<td width=37%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a built-in action, a custom action, or a user interface wizard.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to expFalse, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the expression syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the Action Sequencer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=19%>This value</th>
<th align=left width=81%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=19%>-1</td>
<td width=81%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=19%>-2</td>
<td width=81%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=19%>-3</td>
<td width=81%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=19%>-4</td>
<td width=81%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<h4>Remarks</h4>
<p>
Associated localized text for progress display or logging is specified in the <a href="tref_7het.htm">ActionText table</a>.</p>
<p>
For an example of a sequence table, see <a href="novr_3mqt.htm">Using a Sequence Table</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_installuisequence_table"></a>InstallUISequence Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The InstallUISequence table lists actions that are executed when the top-level <a href="aref_986m.htm">INSTALL action</a> is executed. </p>
<p>
Actions in the install sequence up to the <a href="aref_9fzi.htm">InstallValidate action</a>, and the exit dialogs, are located in the InstallUISequence table. All actions from the InstallValidate through the end of the install sequence are in the <a href="tref_5pid.htm">InstallExecuteSequence table</a>. Because the InstallExecuteSequence table needs to stand alone, it has any necessary initialization actions such as <a href="aref_6jhq.htm">LaunchConditions</a>, <a href="aref_4bam.htm">CostInitialize</a>, <a href="aref_2f8u.htm">FileCost</a>, and the <a href="aref_22we.htm">CostFinalize</a>, and it has the <a href="aref_3b1q.htm">ExecuteAction action</a>.</p>
<p>
The InstallUISequence table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%>Action</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Condition</td>
<td width=37%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>Sequence</td>
<td width=37%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of the action to execute, either a built-in action, a custom action, or a user interface wizard.
<p>
Primary table key.
</dd>
<dt>
Condition</dt>
<dd>
Logical expression. If the expression evaluates to expFalse, the action is skipped. If the expression syntax is invalid, the sequence terminates, returning iesBadActionData. For information on the expression syntax, see <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a>.</dd>
<dt>
Sequence</dt>
<dd>
Number that determines the sequence position in which this action is to be executed.
<p>
A positive value represents the sequence position. A Null value indicates that the action is never to be executed. The following negative values indicate that this action is to be executed if the Action Sequencer returns the associated return code.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=19%>This value</th>
<th align=left width=81%>Corresponds with this return code</th>
</tr>
<tr valign=top>
<td width=19%>-1</td>
<td width=81%>Successful completion (iesSuccess).</td>
</tr>
<tr valign=top>
<td width=19%>-2</td>
<td width=81%>User terminates install (iesUserExit).</td>
</tr>
<tr valign=top>
<td width=19%>-3</td>
<td width=81%>Fatal exit terminates (iesFailure).</td>
</tr>
<tr valign=top>
<td width=19%>-4</td>
<td width=81%>Install is suspended (iesSuspend).</td>
</tr>
</table><br>

</dd>
</dl>
<p>
Zero, all other negative numbers, or a Null value indicate that the action is never to be executed.</p>
<h4>Remarks</h4>
<p>
Associated localized text for progress display or logging is specified in the <a href="tref_7het.htm">ActionText table</a>.</p>
<p>
For an example of a sequence table, see <a href="novr_3mqt.htm">Using a Sequence Table</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi__installvalidate_table"></a>_InstallValidate Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The InstallValidate table is a system table used with the <a href="tref_2yjp.htm">_Sequence table</a> to ensure that the actions occur in the correct order, since some actions have pre- and post-conditional actions. This table is only used during the database validation process.</p>
<p>
The InstallValidate table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Action</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>SectionFlag</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Description</td>
<td width=40%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of action.</dd>
<dt>
SectionFlag</dt>
<dd>
Section flag for location in the sequence table.</dd>
<dt>
Description</dt>
<dd>
Description of sections to which the action belongs.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_launchcondition_table"></a>LaunchCondition Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The LaunchCondition table is used by the <a href="aref_6jhq.htm">LaunchConditions action</a>. It contains a list of conditions, all of which must be satisfied for the action to succeed.</p>
<p>
The LaunchCondition table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>Condition</td>
<td width=39%><a href="tref_6b77.htm#_msi_condition">Condition</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Description</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Condition</dt>
<dd>
Expression that must evaluate to True for installation to begin.</dd>
<dt>
Description</dt>
<dd>
Localizable text to display when the condition fails and the installation must be terminated.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_listbox_table"></a>ListBox Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The lines of a listbox are not treated as individual controls, but they are part of a listbox that functions as a control. The ListBox table defines the values for all listboxes.</p>
<p>
The ListBox table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%></td>
<td width=41%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=26%>Property</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Order</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Value</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Text</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
A named property to be tied to this item. All the items tied to the same property become part of the same listbox.</dd>
<dt>
Order</dt>
<dd>
A positive integer used to determine the ordering of the items that appear in a single listbox. If the listbox is defined as ordered, all items should have an Order value. The integers do not have to be consecutive. If the listbox is defined as unordered, this column is ignored.
<p>
Positive numbers only.
</dd>
<dt>
Value</dt>
<dd>
The value string associated with this item. Selecting the line sets the associated property to this value.</dd>
<dt>
Text</dt>
<dd>
The visible text to be assigned to the item. If this entry or the entire column is missing, the text defaults to the corresponding entry in Value.
</dd>
</dl>
<h4>Remarks</h4>
<p>
<b>Formatting</b></p>
<p>
The contents of the Value and Text fields are formatted by the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function when the control is created, so they can contain any expression that the <b>MsiFormatRecord</b> function can interpret. The formatting occurs only when the control is created, and it is not updated if a property involved in the expression is modified during the life of the control.</p>
<p>&nbsp;</p>

<h1><a name="_msi_listview_table"></a>ListView Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The lines of a listview are not treated as individual controls, but they are part of a listview that functions as a control. The ListView table defines the values for all listviews.</p>
<p>
The ListView table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Property</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Order</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Value</td>
<td width=44%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Text</td>
<td width=44%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>Binary_</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
A named property to be tied to this item. All the items tied to the same property become part of the same listview.</dd>
<dt>
Order</dt>
<dd>
A positive integer used to determine the ordering of the items that appear in a single listview list. The integers do not have to be consecutive. If a listview is defined as ordered, all the items should have an Ordering value. If the listview is defined as unordered, this column is ignored.
<p>
Positive numbers only.
</dd>
<dt>
Value</dt>
<dd>
The value string associated with this item. Selecting the line sets the associated property to this value.</dd>
<dt>
Text</dt>
<dd>
The visible text to be assigned to the item. If this entry or the entire column is missing, the text defaults to the corresponding entry in Value.</dd>
<dt>
Binary_</dt>
<dd>
The image data for the icon. This is a foreign key to the <a href="tref_04px.htm">Binary table</a>.
</dd>
</dl>
<h4>Remarks</h4>
<p>
<b>Formatting</b></p>
<p>
The contents of the Value and Text fields are formatted by the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function when the control is created, so they can contain any expression that the MsiFormatRecord function can interpret. The formatting occurs only when the control is created, and it is not updated if a property involved in the expression is modified during the life of the control.</p>
<p>&nbsp;</p>

<h1><a name="_msi_media_table"></a>Media Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Media table describes the set of disks that make up the source media for the installation.</p>
<p>
The Media table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%>DiskId</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>LastSequence</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>DiskPrompt</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Cabinet</td>
<td width=39%><a href="tref_6b77.htm#_msi_cabinet">Cabinet</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>VolumeLabel</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Source</td>
<td width=39%><a href="tref_6b77.htm#_msi_property">Property</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
DiskId</dt>
<dd>
Determines the sort order for the table.
<p>
Non-negative numbers only. Minimum value is 1.
</dd>
<dt>
LastSequence</dt>
<dd>
File sequence number for the last file for this media.
<p>
Non-negative numbers only.
</dd>
<dt>
DiskPrompt</dt>
<dd>
Disk name, the visible text printed on the disk. This is used to prompt the user when this disk needs to be inserted.</dd>
<dt>
Cabinet</dt>
<dd>
The name of the cabinet if some or all of the files stored on the media are compressed in a cabinet. If cabinets are not being used, this column must be blank (or the entire column can be omitted).</dd>
<dt>
VolumeLabel</dt>
<dd>
The label attributed to the volume. This is the volume label returned by the GetVolumeInformation system API. If the <a href="pref_6uwp.htm">SOURCEDIR property</a> refers to a removable (floppy or CD-ROM) volume, this volume label is used to verify that the proper disk is in the drive before attempting to install files.</dd>
<dt>
Source</dt>
<dd>
The property defining the location of this cabinet file. If the Cabinet field is empty, this value is ignored. If this field is empty, the SOURCEDIR property is used.
</dd>
</dl>
<h4>Remarks</h4>
<p>
<b>Sequence Numbers</b></p>
<p>
The numbers in the LastSequence column specify which of the files in the <a href="tref_4n6t.htm">File table</a> are found on a particular source disk. Each source disk contains all the files whose sequence numbers (as shown in the Sequence column of the File table) are less than or equal to the value in the LastSequence column, and greater than the LastSequence value of the previous disk (or greater than 0, for the first entry in the Media table).</p>
<p>
<b>Cabinet Files</b></p>
<p>
If the Cabinet name is preceded by an at symbol (@), the files referencing this Media table record are packed in a cabinet that is stored within a resource of the launching executable file.</p>
<p>
<b>Determining the SourceMode</b></p>
<p>
The <a href="sref_8gzd.htm">MSI Source Type Summary property</a> determines the source mode for the current install. If this property is set to 2 or 3, a cabinet install is assumed. In this mode, the cabinet files are assumed to exist in the directory indicated by the SOURCEDIR property. If the Source Type value is 0 or 1, all source files are assumed to exist in the tree whose root is indicated by the SOURCEDIR property.</p>
<p>
Note that this only applies to files in the File table that do not have either the Compressed or Uncompressed bits set in the attributes column. These bits override the value of the <a href="sref_8gzd.htm">MSI Source Type Summary property</a> when determining if a particular file is compressed or uncompressed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_mime_table"></a>MIME Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The MIME table contains the association between a MIME context type and the file extension and the CLSID. This is used to generate the MIME information as a part of product advertisement.</p>
<p>
The MIME table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%>ContentType</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Extension_</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>CLSID</td>
<td width=41%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ContentType</dt>
<dd>
Content identifier, typically type/format.</dd>
<dt>
Extension_</dt>
<dd>
Associated extension (without dot). Foreign key into the <a href="tref_219h.htm">Extension table</a>.</dd>
<dt>
CLSID</dt>
<dd>
Associated CLSID.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_9r8u.htm">RegisterMIMEInfo action</a> or the <a href="aref_30oe.htm">UnregisterMIMEInfo action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_movefile_table"></a>MoveFile Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
This table contains a list of files to be moved or copied from a specified source directory to a specified destination directory. </p>
<p>
The MoveFile table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>FileKey</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>SourceName</td>
<td width=38%><a href="tref_6b77.htm#_msi_wildcardfilename">WildCardFilename</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Destname</td>
<td width=38%><a href="tref_6b77.htm#_msi_filename">Filename</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>SourceFolder</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>DestFolder</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Options</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
FileKey</dt>
<dd>
Primary key that uniquely identifies a particular MoveFile record.</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table.</a>. If the component referenced by this key is not selected for installation or removal, no action is taken on this MoveFile entry.</dd>
<dt>
SourceName</dt>
<dd>
Name of the source files to be moved or copied.
<p>
May be left blank (see the description of the SourceFolder column).
</dd>
<dt>
DestName</dt>
<dd>
Name to be given to the original file after it is moved or copied.
<p>
If blank, the destination file is given the same name as the source file.
</dd>
<dt>
SourceFolder</dt>
<dd>
Name of a property whose value is assumed to resolve to the full path to the source directory. If the SourceName column is left blank, the property named in the SourceFolder column is assumed to contain the full path to the source file itself (including the file name).</dd>
<dt>
DestFolder</dt>
<dd>
Name of a property whose value is assumed to resolve to the full path to the destination directory.
<p>
May contain wildcard characters (* and ?).
</dd>
<dt>
Options</dt>
<dd>
Integer value specifying the MoveFile operating mode.
<p>
One of imfoEnum as follows.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Value</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=48%>0 (imfoCopy)</td>
<td width=52%>Copy the source file.</td>
</tr>
<tr valign=top>
<td width=48%>1 (imfoMove)</td>
<td width=52%>Move the source file.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is processed by the <a href="aref_15pq.htm">MoveFiles action</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_odbcattribute_table"></a>ODBCAttribute Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ODBCAttribute table contains information about the attributes of ODBC drivers and translators.</p>
<p>
The ODBCAttribute table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Driver_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Attribute</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Value</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Driver</dt>
<dd>
Internal token name for driver. A primary key for the table.</dd>
<dt>
Attribute</dt>
<dd>
Name of driver attribute. A primary key for the table.</dd>
<dt>
Value</dt>
<dd>
String value for attribute.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_odbcdatasource_table"></a>ODBCDataSource Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ODBCDataSource table lists the data sources belonging to the installation.</p>
<p>
The ODBCDataSource table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>DataSource</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Description</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>DriverDescription</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Registration</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
DataSource</dt>
<dd>
Internal token name for data source. A primary key for the table.</dd>
<dt>
Component_</dt>
<dd>
External key into the Component table.</dd>
<dt>
Description</dt>
<dd>
The localized description registered for this data source.</dd>
<dt>
DriverDescription</dt>
<dd>
Associated driver which may be pre-existing.</dd>
<dt>
Registration</dt>
<dd>
A value of 0 in this column means that the data source is registered per machine. A value of 1 means the data source is registered per user.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_odbcdriver_table"></a>ODBCDriver Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ODBCDriver table lists the ODBC drivers belonging to the installation.</p>
<p>
The ODBCDriver table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Driver</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Description</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>File_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>File_Setup</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Driver</dt>
<dd>
Internal token name for driver. A primary key for the table</dd>
<dt>
Component_</dt>
<dd>
External key into the Component table.</dd>
<dt>
Description</dt>
<dd>
The ODBC key for the driver. This key is localized.</dd>
<dt>
File_</dt>
<dd>
The DLL file for driver listed in the Driver column. This column is a key into the File table.</dd>
<dt>
File_Setup</dt>
<dd>
The setup DLL file for the driver if it is different than from Driver. This is a key into the File table.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_odbcsourceattribute_table"></a>ODBCSourceAttribute Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ODBCSourceAttribute table contains information about the attributes of data sources. </p>
<p>
The ODBCSourceAttribute table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Datasource_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Attribute</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Value</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Datasource_</dt>
<dd>
Internal token name for data source. A primary key for the table.</dd>
<dt>
Attribute</dt>
<dd>
Name of data source attribute. A primary key for the table.</dd>
<dt>
Value</dt>
<dd>
The string value for the attribute.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_odbctranslator_table"></a>ODBCTranslator Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ODBCTranslator table lists the ODBC translators belonging to the installation.</p>
<p>
The ODBCTranslator table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Translator</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Description</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>File_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>File_Setup</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Translator</dt>
<dd>
Internal token name for translator. A primary key for the table.</dd>
<dt>
Component_</dt>
<dd>
External key into the Component table.</dd>
<dt>
Description</dt>
<dd>
The localized description registered for this data source.</dd>
<dt>
File_</dt>
<dd>
The DLL file for translator listed in the Translator column. This column is a key into the File table.</dd>
<dt>
File_Setup</dt>
<dd>
The setup DLL file for the translator if it is different than from Translator. This is a key into the File table.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_patch_table"></a>Patch Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Patch table specifies the file that is to receive a particular patch and the physical location of the patch files on the media images.</p>
<p>
The Patch table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>File_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Sequence</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>PatchSize</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Attributes</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Header</td>
<td width=39%><a href="tref_6b77.htm#_msi_binary">Binary</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File_</dt>
<dd>
The patch is applied to the file specified by the identifier in this column. This is a primary key for the table and it is a foreign key to the <a href="tref_4n6t.htm">File table</a>.</dd>
<dt>
Sequence</dt>
<dd>
This is the position of the patch file in the sequence order of files on the media images. The sequence order must correspond to the order of the files in the patch package cabinet file. This is the primary key for this table.</dd>
<dt>
PatchSize</dt>
<dd>
This column gives the size of the patch in bytes written as a long integer.</dd>
<dt>
Attributes</dt>
<dd>
Integer containing bit flags representing patch attributes. Insert a value of 1 in this column to indicate that the failure to apply this patch is not a fatal error.</dd>
<dt>
Header</dt>
<dd>
This column is the binary stream patch header used for patch validation.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is processed by the <a href="aref_9cby.htm">PatchFiles action</a>. It is usually added to the install package by a transform from a patch package. It is usually not authored directly into an install package.</p>
<p>&nbsp;</p>

<h1><a name="_msi_patchpackage_table"></a>PatchPackage Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The PatchPackage table describes all patch packages that have been applied to this product. For each patch package, the unique identifier for the patch is provided along with information about the media image the patch is located on.</p>
<p>
The PatchPackage table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>PatchId</td>
<td width=39%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Media_</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
PatchId</dt>
<dd>
This column contains a unique identifier for this particular patch.</dd>
<dt>
Media_</dt>
<dd>
This column is a foreign key to the DiskId column of the <a href="tref_4mlh.htm">Media Table</a> and indicates the disk containing the patch package.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is usually added to the install package by a transform from a patch package. It is usually not authored directly into an install package.</p>
<p>&nbsp;</p>

<h1><a name="_msi_progid_table"></a>ProgId Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ProgId table contains information for program IDs and version independent program IDs that must be generated as a part of the product advertisement.</p>
<p>
The ProgId table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>ProgId</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>ProgId_Parent</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Class_</td>
<td width=39%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Description</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Icon_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>IconIndex</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ProgId</dt>
<dd>
The program ID or version independent program ID.</dd>
<dt>
ProgId_Parent</dt>
<dd>
Defined only for version independent program IDs. To define a version independent program ID, place the corresponding ProgID in the Parent column.</dd>
<dt>
Class_</dt>
<dd>
Optional. A foreign key into the <a href="tref_5n8l.htm">Class table</a>. This column must be Null for a version independent ProgId.</dd>
<dt>
Description</dt>
<dd>
Optional, localized description of the associated program ID.</dd>
<dt>
Icon_</dt>
<dd>
Optional. A foreign key into the <a href="tref_7vmt.htm">Icon table</a> specifying the icon file associated with this ProgId. This is written under the DefaultIcon key associated with this ProgId. This column must be Null for a version independent ProgId.</dd>
<dt>
IconIndex</dt>
<dd>
The Icon index into the icon file. This column must be Null for a version independent ProgId.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_property_table"></a>Property Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Property table contains the property names and values for all defined properties in the installation. Properties with Null values are not present in the table.</p>
<p>
The Property table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%>Property</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Value</td>
<td width=40%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
Name of property, must be uppercase if it can be set from the Loader.</dd>
<dt>
Value</dt>
<dd>
String value for property, may never be Null or an empty string.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_publishcomponent_table"></a>PublishComponent Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The PublishComponent table holds the information for cross-product advertisement of components and is used to generate component publishing information as a part of product advertisement. </p>
<p>
The PublishComponent table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%>ComponentID</td>
<td width=39%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Qualifier</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>AppData</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Feature_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Component_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ComponentID</dt>
<dd>
A string GUID that represents the component ID for the feature requested by an application. The component ID in the PublishComponent table is different than the component ID as described in the <a href="tref_09np.htm">Component table</a>. Here it refers to a server that provides the functionality of a component to external clients rather than the component, itself.</dd>
<dt>
Qualifier</dt>
<dd>
A text string that qualifies the value in the ComponentID column. A qualifier is used to distinguish multiple forms of the same component, such as a component that is implemented in multiple languages. This qualifier is referred to by the <a href="msi_3vn8.htm"><b>MsiProvideQualifiedComponent</b></a> function and the <a href="msi_2veb.htm"><b>MsiEnumComponentQualifiers</b></a> function.</dd>
<dt>
AppData</dt>
<dd>
An optional localizable text, owned and often parsed by the application. This can be retrieved with the <b>MsiEnumComponentQualifiers</b> function in the lpApplicationDataBuf buffer.</dd>
<dt>
Feature_</dt>
<dd>
External key into the <a href="tref_0a91.htm">Feature table</a>.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the Component table.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_2r3i.htm">PublishComponents action</a> or the <a href="aref_1ir2.htm">UnpublishComponents action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_radiobutton_table"></a>RadioButton Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Radio buttons are not treated as individual controls, but they are part of a radio button group that functions as a control. The RadioButton table lists the buttons for all the groups.</p>
<p>
The RadioButton table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Property</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Order</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Value</td>
<td width=40%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>X</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Y</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Width</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Height</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Text</td>
<td width=40%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=27%>Help</td>
<td width=40%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Property</dt>
<dd>
A named property to be tied to this radio button. All the buttons tied to the same property become part of the same group.</dd>
<dt>
Order</dt>
<dd>
A positive integer used to determine the ordering of the items within one list. The integers do not have to be consecutive.
<p>
Positive numbers only.
</dd>
<dt>
Value</dt>
<dd>
The value string associated with this button. Selecting the button sets the associated property to this value.</dd>
<dt>
X</dt>
<dd>
The horizontal coordinate within the group of the upper-left corner of the bounding rectangle of the radio button.
<p>
Non-negative numbers only.
</dd>
<dt>
Y</dt>
<dd>
The vertical coordinate within the group of the upper-left corner of the bounding rectangle of the radio button.
<p>
Non-negative numbers only.
</dd>
<dt>
Width</dt>
<dd>
The width of the button.
<p>
Non-negative numbers only.
</dd>
<dt>
Height</dt>
<dd>
The height of the button.
<p>
Non-negative numbers only.
</dd>
<dt>
Text</dt>
<dd>
The visible title to be assigned to the radio button. If the text is too long to be displayed on the control, it is truncated. If the button displays an icon or a bitmap, this entry contains the name of the picture (a key into the <a href="tref_04px.htm">Binary table</a>). There is no way to show both a picture and text on a button.</dd>
<dt>
Help</dt>
<dd>
The Help strings used with the button. The text is optional. The string is divided into two parts, divided by a separator character (|). The first part of the string is used as ToolTip text (this text is shown by screen readers for controls that contain a picture). The second part is used for context-sensitive Help. The separator character is required even if only one of the two kinds of text is present.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The integer values for x, y, width, and height are in the installer units, not dialog units. An installer unit is equal to one-twelfth the height of the system font. Coordinates for the controls are relative to the billboard.</p>
<p>
<b>Positioning</b></p>
<p>
The coordinates of the buttons are given relative to the group. If the coordinates of the group are changed, the buttons within the group remain in the same relative position to each other.</p>
<p>
<b>Formatting</b></p>
<p>
The contents of the Value and Text fields are formatted by the <a href="qref_3t2c.htm"><b>MsiFormatRecord</b></a> function when the control is created, so they can contain any expression that the <b>MsiFormatRecord</b> function can interpret. The formatting occurs only when the control is created, and it is not updated if a property involved in the expression is modified during the life of the control.</p>
<p>&nbsp;</p>

<h1><a name="_msi_registry_table"></a>Registry Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Registry table holds the registry information that the application needs to set in the system registry. </p>
<p>
The Registry table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>Registry</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Root</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Key</td>
<td width=38%><a href="tref_6b77.htm#_msi_regpath">RegPath</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Name</td>
<td width=38%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Value</td>
<td width=38%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Registry</dt>
<dd>
The key for this table.</dd>
<dt>
Root</dt>
<dd>
The predefined root key for the registry value.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Value</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=48%>0</td>
<td width=52%>HKEY_CLASSES_ROOT</td>
</tr>
<tr valign=top>
<td width=48%>1</td>
<td width=52%>HKEY_CURRENT_USER</td>
</tr>
<tr valign=top>
<td width=48%>2</td>
<td width=52%>HKEY_LOCAL_MACHINE</td>
</tr>
<tr valign=top>
<td width=48%>3</td>
<td width=52%>HKEY_USERS</td>
</tr>
</table><br>

</dd>
<dt>
Key</dt>
<dd>
The key for the registry value.</dd>
<dt>
Name</dt>
<dd>
The registry value name. If Null, the data entered into the Value column are written to the default registry key.
<p>
If the Value column is Null, the strings shown in the following table in the Name column have special significance.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=13%>String</th>
<th align=left width=87%>Meaning</th>
</tr>
<tr valign=top>
<td width=13%>+</td>
<td width=87%>The key is to be created, if absent, when the component is installed.</td>
</tr>
<tr valign=top>
<td width=13%>-</td>
<td width=87%>The key is to be deleted, if present, with all of its values and subkeys, when the component is uninstalled.</td>
</tr>
<tr valign=top>
<td width=13%>*</td>
<td width=87%>The key is to be created, if absent, when the component is installed. Additionally, the key is to be deleted, if present, with all of its values and subkeys, when the component is uninstalled.</td>
</tr>
</table><br>

</dd>
<dt>
Value</dt>
<dd>
The registry value.
<p>
KeyFormatted. If the Value is preceded by a pound symbol (#), the value is interpreted as follows.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=13%>String</th>
<th align=left width=87%>Meaning</th>
</tr>
<tr valign=top>
<td width=13%>#x</td>
<td width=87%>The value is interpreted and stored as a hexadecimal value (REG_BINARY).</td>
</tr>
<tr valign=top>
<td width=13%>#%</td>
<td width=87%>The value is interpreted and stored as an expandable string (REG_EXPAND_SZ).</td>
</tr>
<tr valign=top>
<td width=13%>#</td>
<td width=87%>The value is interpreted and stored as an integer (REG_INTEGER).</td>
</tr>
</table><br>

</dd>
</dl>
<ul>
<li>
If the value contains the sequence [~], then the value is interpreted as a Null-delimited list of strings (REG_MULTI_SZ). </li>
<li>
The sequence [~] within the value separates the individual strings and is interpreted and stored as a Null character.</li>
<li>
If a [~] precedes the string list, the strings are to be appended to any existing registry value strings. If an appending string already occurs in the registry value, the original occurrence of the string is removed.</li>
<li>
If a [~] follows the end of the string list, the strings are to be prepended to any existing registry value strings. If a prepending string already occurs in the registry value, the original occurrence of the string is removed.</li>
<li>
If a [~] is at both the beginning and the end or at neither the beginning nor the end of the string list, the strings are to replace any existing registry value strings. </li>
<li>
Otherwise, the value is interpreted and stored as a string (REG_SZ). </li>
<li>
If the value begins with two or more consecutive pound symbols (#), the value is interpreted and stored as a string, ignoring the first #.</li>
</ul>
<dl>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> referencing the component that controls the installation of the registry value.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The registry information is written out to the system registry when the corresponding component has been selected to be installed, either locally or run from source.</p>
<p>
This table is referred to when the <a href="aref_1cmm.htm">WriteRegistryValues action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_reglocator_table"></a>RegLocator Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The RegLocator table holds the information needed to find a file or directory using the registry.</p>
<p>
The RegLocator table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%>Signature_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Root</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Key</td>
<td width=41%><a href="tref_6b77.htm#_msi_regpath">RegPath</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Name</td>
<td width=41%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Type</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Signature_</dt>
<dd>
The Signature_ represents a unique file signature and is also the external key into the <a href="tref_149x.htm">Signature table</a>. If the key is absent from the Signature table, the search is assumed to be for the presence of a directory pointed to by the RegLocator table.
<p>
External key to column one of the Signature table.
</dd>
<dt>
Root</dt>
<dd>
The predefined root key for the registry value.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=44%>Value</th>
<th align=left width=56%>Root Key</th>
</tr>
<tr valign=top>
<td width=44%>0</td>
<td width=56%>HKEY_CLASSES_ROOT</td>
</tr>
<tr valign=top>
<td width=44%>1</td>
<td width=56%>HKEY_CURRENT_USER</td>
</tr>
<tr valign=top>
<td width=44%>2</td>
<td width=56%>HKEY_LOCAL_MACHINE</td>
</tr>
<tr valign=top>
<td width=44%>3</td>
<td width=56%>HKEY_USERS</td>
</tr>
</table><br>

</dd>
<dt>
Key</dt>
<dd>
The key for the registry value.</dd>
<dt>
Name</dt>
<dd>
The registry value name.</dd>
<dt>
Type</dt>
<dd>
A Boolean value that determines if the registry value is a file name or a directory location.
<p>
If absent, Type is assumed to be 1, denoting a file name search.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=41%>Value</th>
<th align=left width=59%>Meaning</th>
</tr>
<tr valign=top>
<td width=41%>0</td>
<td width=59%>Directory</td>
</tr>
<tr valign=top>
<td width=41%>1</td>
<td width=59%>File name</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table's columns are generally not localized. If an author decides to search for products in multiple languages, then there can be a separate entry included in the table for each language.</p>
<p>&nbsp;</p>

<h1><a name="_msi_removefile_table"></a>RemoveFile Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The RemoveFile table contains a list of files to be removed by the <a href="aref_9xny.htm">RemoveFiles action</a>. Setting the FileName column of this table to Null supports the removal of empty folders. </p>
<p>
The RemoveFile table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%>FileKey</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>FileName</td>
<td width=38%><a href="tref_6b77.htm#_msi_wildcardfilename">WildCardFilename</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>DirProperty</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>InstallMode</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
FileKey</dt>
<dd>
Primary key used to identify a particular file entry.</dd>
<dt>
Component_</dt>
<dd>
External key referencing the component that controls the file to be removed.
<p>
External key to column one of the <a href="tref_09np.htm">Component table</a>.
</dd>
<dt>
FileName</dt>
<dd>
Name of the file to be removed. If this column is null, then the specified folder will be removed if it is empty.</dd>
<dt>
DirProperty</dt>
<dd>
Name of a property whose value is assumed to resolve to the full path to the folder of the file to be removed. The property can be the name of a directory in the <a href="tref_6an9.htm">Directory table</a>, a property set by the <a href="tref_0w9x.htm">AppSearch table</a>, or any other property that represents a full path.</dd>
<dt>
InstallMode</dt>
<dd>
Must be one of the following values.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=15%>Value</th>
<th align=left width=85%>Meaning</th>
</tr>
<tr valign=top>
<td width=15%>1</td>
<td width=85%>Remove only when the associated component is being installed (iisLocal or iisSource).</td>
</tr>
<tr valign=top>
<td width=15%>2</td>
<td width=85%>Remove only when the associated component is being removed (iisAbsent).</td>
</tr>
<tr valign=top>
<td width=15%>3</td>
<td width=85%>Remove in either of the above cases.</td>
</tr>
</table><br>

</dd>
</dl>
<h4>Remarks</h4>
<p>
The file references in this table are processed by the <a href="aref_9xny.htm">RemoveFiles action</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_removeinifile_table"></a>RemoveIniFile Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The RemoveIniFile table contains the information an application needs to delete from a .ini file. </p>
<p>
The RemoveIniFile table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%></td>
<td width=38%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=30%>RemoveIniFile</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>FileName</td>
<td width=38%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Directory_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Section</td>
<td width=38%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Key</td>
<td width=38%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Value</td>
<td width=38%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Action</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
RemoveIniFile</dt>
<dd>
The key for this table.</dd>
<dt>
FileName</dt>
<dd>
The .ini file name in which to delete the information.</dd>
<dt>
Directory_</dt>
<dd>
External key into the <a href="tref_6an9.htm">Directory table</a> indicating the directory in which the .ini file resides.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Section</dt>
<dd>
The .ini file section.</dd>
<dt>
Key</dt>
<dd>
The .ini file key below the section.</dd>
<dt>
Value</dt>
<dd>
The value to be deleted. The value is required when Action is 4.</dd>
<dt>
Action</dt>
<dd>
The type of modification to be made.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Value</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=48%>2</td>
<td width=52%>Deletes .ini entry.</td>
</tr>
<tr valign=top>
<td width=48%>4</td>
<td width=52%>Deletes a tag from a .ini entry.</td>
</tr>
</table><br>

</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> referencing the component that controls the deletion of the .ini value.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The .ini file information is deleted when the corresponding Component has been selected to be installed, either locally or run from source. </p>
<p>
This table is referred to when the <a href="aref_4tv2.htm">RemoveIniValues action</a> is executed.</p>
<p>
If the Directory_ column is specified as null, the ini file location is the standard Windows ini location which is the Windows directory by default.</p>
<p>&nbsp;</p>

<h1><a name="_msi_removeregistry_table"></a>RemoveRegistry Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The RemoveRegistry table contains the registry information the application needs to delete from the system registry. </p>
<p>
The RemoveRegistry table has the following columns.</p>
<table cellspacing=4 cols=6>
<tr valign=top>
<th align=left width=9%>Column</th>
<th align=left width=12%>Type</th>
<th align=left width=4%>Key</th>
<th align=left width=8%>Nullable</th>
</tr>
<tr valign=top>
<td colspan=3 width=25%></td>
<td colspan=2 width=29%></td>
<td width=46%></td>
</tr>
<tr valign=top>
<td width=9%>RemoveRegistry</td>
<td width=12%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=4%>Y</td>
<td width=8%>N</td>
</tr>
<tr valign=top>
<td width=9%>Root</td>
<td width=12%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=4%></td>
<td width=8%>N</td>
</tr>
<tr valign=top>
<td width=9%>Key</td>
<td width=12%><a href="tref_6b77.htm#_msi_regpath">RegPath</a></td>
<td width=4%></td>
<td width=8%>N</td>
</tr>
<tr valign=top>
<td width=9%>Name</td>
<td width=12%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=4%></td>
<td width=8%>Y</td>
</tr>
<tr valign=top>
<td width=9%>Component_</td>
<td width=12%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=4%></td>
<td width=8%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
RemoveRegistry</dt>
<dd>
The key for this table.</dd>
<dt>
Root</dt>
<dd>
The predefined root key for the registry value.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=48%>Value</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=48%>0</td>
<td width=52%>HKEY_CLASSES_ROOT</td>
</tr>
<tr valign=top>
<td width=48%>1</td>
<td width=52%>HKEY_CURRENT_USER</td>
</tr>
<tr valign=top>
<td width=48%>2</td>
<td width=52%>HKEY_LOCAL_MACHINE</td>
</tr>
<tr valign=top>
<td width=48%>3</td>
<td width=52%>HKEY_USERS</td>
</tr>
</table><br>

</dd>
<dt>
Key</dt>
<dd>
The key for the registry value.</dd>
<dt>
Name</dt>
<dd>
The registry value name. 
<p>
The following string in the Name column have special significance.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=13%>String</th>
<th align=left width=87%>Meaning</th>
</tr>
<tr valign=top>
<td width=13%>"-"</td>
<td width=87%>The key is to be deleted, if present, with all of its values and subkeys, when the component is installed.</td>
</tr>
</table><br>

</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> referencing the component that controls the deletion of the registry value.
<p>
External key to column one of the Component table.

</dd>
</dl>
<h4>Remarks</h4>
<p>
The registry information is deleted from the system registry when the corresponding component has been selected to be installed, either locally or run from source. </p>
<p>
This table is referred to when the <a href="aref_5mem.htm">RemoveRegistryValues action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_reservecost_table"></a>ReserveCost Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ReserveCost table is an optional table that allows the author to reserve a specified amount of disk space in any directory, depending on the installation state of a component.</p>
<p>
The ReserveCost table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=31%>Column</th>
<th align=left width=37%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=31%></td>
<td width=37%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=31%>ReserveKey</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>Component_</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=31%>ReserveFolder</td>
<td width=37%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>ReserveLocal</td>
<td width=37%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=31%>ReserveSource</td>
<td width=37%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ReserveKey</dt>
<dd>
Primary key that uniquely identifies a particular ReserveCost table entry.</dd>
<dt>
Component_</dt>
<dd>
Reserve a specified amount of space if this component is to be installed.
<p>
External key to column one of the <a href="tref_09np.htm">Component Table</a>.
</dd>
<dt>
ReserveFolder</dt>
<dd>
This column contains the name of a property that is the full path to the destination directory. This property name will typically be the name of a directory in the Directory table or the name of a property set obtained using the <a href="aref_16zy.htm">Appsearch action</a>. This will add the amount of disk space specified in ReserveLocal or ReserveSource to the volume cost of the device containing the directory.</dd>
<dt>
ReserveLocal</dt>
<dd>
Disk space to reserve if the linked component is installed locally.</dd>
<dt>
ReserveSource</dt>
<dd>
Disk space to reserve if the linked component is installed to run from the source location.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Reserving cost in this way could be useful for authors who want to ensure that a minimum amount of disk space will be available after the installation is completed. For example, this disk space might be reserved for user documents or for application files (such as index files) that are created only after the application is started following installation. The ReserveCost table also allows custom actions to specify an approximate cost for any files, registry entries, or other items that the custom action might install.</p>
<p>&nbsp;</p>

<h1><a name="_msi_resource_table"></a>Resource Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Resource table contains resource data to be written into executables or DLLs. </p>
<p>
The Resource table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=25%>Column</th>
<th align=left width=42%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=25%></td>
<td width=42%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=25%>File_</td>
<td width=42%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>ResType</td>
<td width=42%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>ResId</td>
<td width=42%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>Data</td>
<td width=42%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File_</dt>
<dd>
File identifier, referencing the <a href="tref_4n6t.htm">File table</a> entry containing the file specification.
<p>
External key to column one of the File table.
</dd>
<dt>
ResType</dt>
<dd>
Resource type to update. 
<p>
Non-negative numbers only. Can be a user-defined resource type or one of the following predefined resource types.

<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=15%>Value</th>
<th align=left width=33%>Resource Type</th>
<th align=left width=52%>Meaning</th>
</tr>
<tr valign=top>
<td width=15%>9</td>
<td width=33%>RT_ACCELERATOR</td>
<td width=52%>Accelerator table</td>
</tr>
<tr valign=top>
<td width=15%>21</td>
<td width=33%>RT_ANICURSOR</td>
<td width=52%>Animated cursor</td>
</tr>
<tr valign=top>
<td width=15%>22</td>
<td width=33%>RT_ANIICON</td>
<td width=52%>Animated icon</td>
</tr>
<tr valign=top>
<td width=15%>2</td>
<td width=33%>RT_BITMAP </td>
<td width=52%>Bitmap resource</td>
</tr>
<tr valign=top>
<td width=15%>1</td>
<td width=33%>RT_CURSOR </td>
<td width=52%>Hardware-dependent cursor resource</td>
</tr>
<tr valign=top>
<td width=15%>5</td>
<td width=33%>RT_DIALOG </td>
<td width=52%>Dialog box</td>
</tr>
<tr valign=top>
<td width=15%>8</td>
<td width=33%>RT_FONT </td>
<td width=52%>Font resource</td>
</tr>
<tr valign=top>
<td width=15%>7</td>
<td width=33%>RT_FONTDIR </td>
<td width=52%>Font directory resource</td>
</tr>
<tr valign=top>
<td width=15%>12</td>
<td width=33%>RT_GROUP_CURSOR </td>
<td width=52%>Hardware-independent cursor resource</td>
</tr>
<tr valign=top>
<td width=15%>14</td>
<td width=33%>RT_GROUP_ICON </td>
<td width=52%>Hardware-independent icon resource</td>
</tr>
<tr valign=top>
<td width=15%>3</td>
<td width=33%>RT_ICON </td>
<td width=52%>Hardware-dependent icon resource</td>
</tr>
<tr valign=top>
<td width=15%>4</td>
<td width=33%>RT_MENU </td>
<td width=52%>Menu resource</td>
</tr>
<tr valign=top>
<td width=15%>11</td>
<td width=33%>RT_MESSAGETABLE </td>
<td width=52%>Message-table entry</td>
</tr>
<tr valign=top>
<td width=15%>10</td>
<td width=33%>RT_RCDATA </td>
<td width=52%>Application-defined resource (raw data)</td>
</tr>
<tr valign=top>
<td width=15%>6</td>
<td width=33%>RT_STRING </td>
<td width=52%>String-table entry</td>
</tr>
<tr valign=top>
<td width=15%>16</td>
<td width=33%>RT_VERSION </td>
<td width=52%>Version resource</td>
</tr>
</table>
</dd>
<dt>
ResId</dt>
<dd>
Resource ID to update.
<p>
Non-negative numbers only. 
</dd>
<dt>
Data</dt>
<dd>
Data to write.
<p>
If the text string contains property parameters (a property name within square brackets), the current values for those properties are substituted into the string. If the resultant string begins with #x, the string is treated as a hexadecimal value, and the resource is updated with the binary value.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_2er2.htm">UpdateResources action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_selfreg_table"></a>SelfReg Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The SelfReg table contains information about modules that need to be self-registered. The installer calls the DllRegisterServer() function at the time of installing the module and the DllUnregisterServer() function at the time of uninstalling the module.</p>
<p>
The SelfReg table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=38%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%></td>
<td width=38%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=30%>File_</td>
<td width=38%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=30%>Cost</td>
<td width=38%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
File_</dt>
<dd>
External key into the <a href="tref_4n6t.htm">File table</a> indicating the module that needs to be registered.
<p>
External key to column one of the File table.
</dd>
<dt>
Cost</dt>
<dd>
The cost of registering the module.
<p>
Non-negative numbers only.

</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_servicecontrol_table"></a>ServiceControl Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ServiceControl table is used to control installed or uninstalled services. </p>
<p>
The ServiceControl table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=29%>Type</th>
<th align=left width=23%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%></td>
<td width=29%></td>
<td width=23%></td>
<td width=18%></td>
</tr>
<tr valign=top>
<td width=30%>ServiceControl</td>
<td width=29%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=23%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>Name</td>
<td width=29%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>Event</td>
<td width=29%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>Arguments</td>
<td width=29%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Wait</td>
<td width=29%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=29%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ServiceControl</dt>
<dd>
This is the primary key of this table.</dd>
<dt>
Name</dt>
<dd>
This column is the string naming the service. This column can be used to control a service that is not installed.</dd>
<dt>
Event</dt>
<dd>
This column contains the operations to be performed on the name service. The values are bitfields that can be combined into a single value that represents several operations.
<p>
The following values are only used during an install.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=13%>Value</th>
<th align=left width=87%>Meaning</th>
</tr>
<tr valign=top>
<td width=13%>1</td>
<td width=87%>Starts the service during the StartServices action.</td>
</tr>
<tr valign=top>
<td width=13%>2</td>
<td width=87%>Stops the service during the StopServices action.</td>
</tr>
<tr valign=top>
<td width=13%>4</td>
<td width=87%>&lt;reserved&gt;</td>
</tr>
<tr valign=top>
<td width=13%>8</td>
<td width=87%>Deletes the service during the DeleteServices action.</td>
</tr>
</table><br>


<p>
The following values are only used during an uninstall

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=13%>Value</th>
<th align=left width=87%>Meaning</th>
</tr>
<tr valign=top>
<td width=13%>16</td>
<td width=87%>Starts the service during the StartServices action.</td>
</tr>
<tr valign=top>
<td width=13%>32</td>
<td width=87%>Stops the service during the StopServices action.</td>
</tr>
<tr valign=top>
<td width=13%>64</td>
<td width=87%>&lt;reserved&gt;</td>
</tr>
<tr valign=top>
<td width=13%>128</td>
<td width=87%>Deletes the service during the DeleteServices action.</td>
</tr>
</table><br>

</dd>
<dt>
Arguments</dt>
<dd>
A list of arguments for starting services. The arguments are separated by null characters [~]. For example, the list of arguments One, Two, and Three are listed as: One[~]Two[~]Three. </dd>
<dt>
Wait</dt>
<dd>
A value of 1 in this column means to wait until the service actually completes before proceeding. This implies that the event is critical to the install, and that if the event fails the resulting error cannot be ignored. A value of 0 in this column means to wait only until the service control manager (SCM) reports that this service is in a pending state.</dd>
<dt>
Component_</dt>
<dd>
External key to column one of the <a href="tref_09np.htm">Component Table</a>.
</dd>
</dl>
<h4>Remarks</h4>
<p>
None.</p>
<p>&nbsp;</p>

<h1><a name="_msi_serviceinstall_table"></a>ServiceInstall Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The ServiceInstall table is used to install a service.</p>
<p>
The ServiceInstall table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=30%>Column</th>
<th align=left width=29%>Type</th>
<th align=left width=23%>Key</th>
<th align=left width=18%>Nullable</th>
</tr>
<tr valign=top>
<td width=30%></td>
<td width=29%></td>
<td width=23%></td>
<td width=18%></td>
</tr>
<tr valign=top>
<td width=30%>ServiceInstall</td>
<td width=29%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=23%>Y</td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>Name</td>
<td width=29%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>DisplayName</td>
<td width=29%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>ServiceType</td>
<td width=29%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>StartType</td>
<td width=29%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>ErrorControl</td>
<td width=29%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
<tr valign=top>
<td width=30%>LoadOrderGroup</td>
<td width=29%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Dependencies</td>
<td width=29%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>StartName</td>
<td width=29%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Password</td>
<td width=29%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=23%></td>
<td width=18%>Y</td>
</tr>
<tr valign=top>
<td width=30%>Component_</td>
<td width=29%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=23%></td>
<td width=18%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
ServiceInstall</dt>
<dd>
This is the primary key for the table.</dd>
<dt>
Name</dt>
<dd>
This column is the string that gives the service name to install. The string has a maximum length of 256 characters. The service control manager database preserves the case of the characters in the service name, but comparisons of service names are case insensitive. Forward-slash (/) and back-slash (\) are invalid service name characters.</dd>
<dt>
DisplayName</dt>
<dd>
This column is the string that user interface programs use to identify the service. The string has a maximum length of 256 characters. The service control manager preserves the case of the display name, but display name comparisons are case insensitive.</dd>
<dt>
ServiceType</dt>
<dd>
This column is a set of bit flags that specify the type of service. One of the following service types must be specified in this column.
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=38%>Type of Service</th>
<th align=left width=22%>Value</th>
<th align=left width=40%>Description</th>
</tr>
<tr valign=top>
<td width=38%>SERVICE_WIN32_OWN_PROCESS</td>
<td width=22%>0x00000010</td>
<td width=40%>A Microsoft  Win32  service that runs its own process.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_WIN32_SHARE_PROCESS</td>
<td width=22%>0x00000020</td>
<td width=40%>A Win32 service that shares a process.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_INTERACTIVE_PROCESS</td>
<td width=22%>0x00000100</td>
<td width=40%>A Win32 service that interacts with the desktop. This value cannot be used alone and must be added to one of the two previous types.</td>
</tr>
</table><br>


<p>
The following types of service are unsupported.

<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=38%>Type of Service</th>
<th align=left width=22%>Value</th>
<th align=left width=40%>Description</th>
</tr>
<tr valign=top>
<td width=38%>SERVICE_KERNEL_DRIVER</td>
<td width=22%>0x00000001</td>
<td width=40%>A driver service.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_FILE_SYSTEM_DRIVER</td>
<td width=22%>0x00000002</td>
<td width=40%>A file system driver service.</td>
</tr>
</table><br>

</dd>
<dt>
StartType</dt>
<dd>
This column is a set of bit flags that specify when to start the service. One of the following types of service start must be specified in this column.
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=38%>Type of Service Start</th>
<th align=left width=22%>Value</th>
<th align=left width=40%>Description</th>
</tr>
<tr valign=top>
<td width=38%>SERVICE_AUTO_START </td>
<td width=22%>0x00000002</td>
<td width=40%>A service start during startup of the system.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_DEMAND_START </td>
<td width=22%>0x00000003</td>
<td width=40%>A service start when the service control manager calls the <object id=alink_1 type="application/x-oleobject"
	classid="clsid:adb880a6-d8ff-11cf-9377-00aa003b7a11">
<PARAM name="Command" value="ALink,MENU">
<PARAM name="DefaultTopic" value="../../notopic_0pk4.htm">
<PARAM name="Item1" value="">
<PARAM name="Item2" value="_win32_startservice">
</object><a href=JavaScript:alink_1.Click()><b>StartService</b></a> function.</td>
</tr>
</table><br>


<p>
The following types of service starts are valid only for driver services.

<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=38%>Type of Driver Service Start</th>
<th align=left width=22%>Value</th>
<th align=left width=40%>Description</th>
</tr>
<tr valign=top>
<td width=38%>SERVICE_BOOT_START </td>
<td width=22%>0x00000000</td>
<td width=40%>A device driver started by the operating system loader.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_SYSTEM_START </td>
<td width=22%>0x00000001</td>
<td width=40%>A device driver started by calling the <b>IoInitSystem</b> function. Use this in the <a href="tref_1691.htm">ServiceControl Table</a>, with the StartServices action put after the InstallServices action, to start a driver service during an install.</td>
</tr>
</table><br>

</dd>
<dt>
ErrorControl</dt>
<dd>
This column specifies the action taken by the startup program if the service fails to start during startup. These values affect the ServiceControl StartService events for installed services. One of the following error control flags must be specified in this column.
<table cellspacing=4 cols=3>
<tr valign=top>
<th align=left width=38%>Error Control Flag</th>
<th align=left width=22%>Value</th>
<th align=left width=40%>Startup Program's Action</th>
</tr>
<tr valign=top>
<td width=38%>SERVICE_ERROR_IGNORE </td>
<td width=22%>0x00000000</td>
<td width=40%>Logs the error and continues with the startup operation.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_ERROR_NORMAL </td>
<td width=22%>0x00000001</td>
<td width=40%>Logs the error, displays a message box and continues the startup operation.</td>
</tr>
<tr valign=top>
<td width=38%>SERVICE_ERROR_CRITICAL </td>
<td width=22%>0x00000003</td>
<td width=40%>Logs the error if it is possible and the system is restarted with the last configuration known to be good. If the last-known-good configuration is being started, the startup operation fails.</td>
</tr>
</table><br>

</dd>
<dt>
LoadOrderGroup</dt>
<dd>
This column contains the string that names the load ordering group of which this service is a member. Specify NULL or an empty string if the service does not belong to a group.</dd>
<dt>
Dependencies</dt>
<dd>
This column is a list of names of services or load ordering groups that the system must start before this service. Separate names in the list by Nulls. If the service has no dependencies, then specify NULL or an empty string. Dependency on a group means that the service can run if at least one member of the group is running after an attempt to start all members of the group. Because services and service groups share the same name space, group names must have the prefix: SC_GROUP_IDENTIFIER.</dd>
<dt>
StartName</dt>
<dd>
The service will be logged on as the name given by the string in this column. If the service type is SERVICE_WIN32_OWN_PROCESS use an account name in the form: DomainName\UserName. If the account belongs to the built-in domain it is permitted to specify .\UserName. The LocalSystem account must be used if the type of service is SERVICE_WIN32_SHARE_PROCESS. The <object id=alink_2 type="application/x-oleobject"
	classid="clsid:adb880a6-d8ff-11cf-9377-00aa003b7a11">
<PARAM name="Command" value="ALink,MENU">
<PARAM name="DefaultTopic" value="../../notopic_0pk4.htm">
<PARAM name="Item1" value="">
<PARAM name="Item2" value="_win32_createservice">
</object><a href=JavaScript:alink_2.Click()><b>CreateService</b></a> function uses the LocalSystem account if StartName is specified as NULL and most services will therefore leave this column blank.</dd>
<dt>
Password</dt>
<dd>
This string is the password to the account name in the <i>IpServiceStartName</i> parameter. The service has no password if the pointer in <i>IpServiceStartName</i> is NULL or if it points to an empty string. The Startname of LocalSystem is NULL, and therefore the password for <i>lpServiceStartName</i> in this instance is NULL, so most services will leave this column blank.

<p>
<b>Note</b>&nbsp;&nbsp;Services installed with a user name and password cannot be rolled back when deleted.

</dd>
<dt>
Component_</dt>
<dd>
External key to column one of the <a href="tref_09np.htm">Component Table</a>.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table has most of the parameters to the Win32 <object id=alink_3 type="application/x-oleobject"
	classid="clsid:adb880a6-d8ff-11cf-9377-00aa003b7a11">
<PARAM name="Command" value="ALink,MENU">
<PARAM name="DefaultTopic" value="../../notopic_0pk4.htm">
<PARAM name="Item1" value="">
<PARAM name="Item2" value="_win32_createservice">
</object><a href=JavaScript:alink_3.Click()><b>CreateService</b></a> function. </p>
<p>&nbsp;</p>

<h1><a name="_msi_shortcut_table"></a>Shortcut Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Shortcut table holds the information the application needs to create Shortcuts on the user's computer. </p>
<p>
The Shortcut table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%></td>
<td width=41%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=26%>Shortcut</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Directory_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Name</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Component_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Target</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Arguments</td>
<td width=41%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Description</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>HotKey</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Icon_</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>IconIndex</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>ShowCmd</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>WkDir</td>
<td width=41%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Shortcut</dt>
<dd>
The key value for this table.</dd>
<dt>
Directory_</dt>
<dd>
External key into the <a href="tref_6an9.htm">Directory table</a> specifying the directory into which the Shortcut file is created.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Name</dt>
<dd>
The name of the Shortcut to be created.</dd>
<dt>
Component_</dt>
<dd>
External key into the <a href="tref_09np.htm">Component table</a> specifying the component whose selection determines if the Shortcut is created (or deleted).
<p>
External key to column one of the Component table.
</dd>
<dt>
Target</dt>
<dd>
The Shortcut target. This is the key into the <a href="tref_0a91.htm">Feature table</a> in case of advertised Shortcuts. For non-advertised Shortcuts, it is a property that is expanded to a file or a folder that the Shortcut points to. For more information, see the <a href="aref_7uzy.htm">CreateShortcuts action</a>.
<p>
External key to column one of the Feature table or KeyFormatted.
</dd>
<dt>
Arguments</dt>
<dd>
The command-line arguments for the Shortcut.</dd>
<dt>
Description</dt>
<dd>
The description of the Shortcut.</dd>
<dt>
HotKey</dt>
<dd>
The hotkey for the Shortcut. 
<p>
Non-negative numbers only. The low-order byte contains the virtual-key code for the key, and the high-order byte contains modifier flags.
</dd>
<dt>
Icon_</dt>
<dd>
External key to column one of the <a href="tref_7vmt.htm">Icon table</a>.</dd>
<dt>
IconIndex</dt>
<dd>
The icon index for the Shortcut.
<p>
Non-negative numbers only. 
</dd>
<dt>
ShowCmd</dt>
<dd>
The Show command for the application window.
<p>
The following values may be used. The values are exactly as defined for the Windows API function ShowWindow.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=24%>Value</th>
<th align=left width=76%>Meaning</th>
</tr>
<tr valign=top>
<td colspan=2 width=100%></td>
</tr>
<tr valign=top>
<td width=24%>0</td>
<td width=76%>SW_HIDE</td>
</tr>
<tr valign=top>
<td width=24%>1</td>
<td width=76%>SW_SHOWNORMAL</td>
</tr>
<tr valign=top>
<td width=24%>2</td>
<td width=76%>SW_SHOWMINIMIZED</td>
</tr>
<tr valign=top>
<td width=24%>3</td>
<td width=76%>SW_SHOWMAXIMIZED</td>
</tr>
<tr valign=top>
<td width=24%>4</td>
<td width=76%>SW_SHOWNOACTIVATE</td>
</tr>
<tr valign=top>
<td width=24%>5</td>
<td width=76%>SW_SHOW</td>
</tr>
<tr valign=top>
<td width=24%>6</td>
<td width=76%>SW_MINIMIZE</td>
</tr>
<tr valign=top>
<td width=24%>7</td>
<td width=76%>SW_SHOWMINNOACTIVE</td>
</tr>
<tr valign=top>
<td width=24%>8</td>
<td width=76%>SW_SHOWNA</td>
</tr>
<tr valign=top>
<td width=24%>9</td>
<td width=76%>SW_RESTORE</td>
</tr>
<tr valign=top>
<td width=24%>10</td>
<td width=76%>SW_SHOWDEFAULT</td>
</tr>
<tr valign=top>
<td width=24%>10</td>
<td width=76%>SW_MAX</td>
</tr>
</table><br>

</dd>
<dt>
WkDir</dt>
<dd>
The name of the property that has the path of the working directory for the Shortcut.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The Shortcuts are created only if the IShellLink interface is present on the system. An advertised shortcut is created when the corresponding feature has been enabled. A non-advertised shortcut is created when the  corresponding component has been selected to be installed, either locally or run from source.</p>
<p>
This table is referred to when the <a href="aref_7uzy.htm">CreateShortcuts action</a> and the <a href="aref_6t66.htm">RemoveShortcuts action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_signature_table"></a>Signature Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Signature table holds the information that uniquely identifies a file signature. </p>
<p>
The Signature table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>Signature</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>FileName</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>MinVersion</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>MaxVersion</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>MinSize</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>MaxSize</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>MinDate</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>MaxDate</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Languages</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Signature</dt>
<dd>
The Signature represents a unique file signature.</dd>
<dt>
FileName</dt>
<dd>
The name of the file.</dd>
<dt>
MinVersion</dt>
<dd>
The minimum version of the file. If specified, the file under inspection must have a version that is at least equal to MinVersion.</dd>
<dt>
MaxVersion</dt>
<dd>
The maximum version of the file. If specified, the file under inspection must have a version that is at most equal to MaxVersion.</dd>
<dt>
MinSize</dt>
<dd>
The minimum size of the file. If specified, the file under inspection must have a size that is at least equal to MinSize.
<p>
Non-negative numbers only.
</dd>
<dt>
MaxSize</dt>
<dd>
The maximum size of the file. If specified, the file under inspection must have a size that is at most equal to MaxSize.
<p>
Non-negative numbers only.
</dd>
<dt>
MinDate</dt>
<dd>
The minimum creation date of the file. If specified, the file under inspection must have a creation date that is at least equal to MinDate.
<p>
Non-negative numbers only.
</dd>
<dt>
MaxDate</dt>
<dd>
The maximum creation date of the file. If specified, the file under inspection must have a creation date that is at most equal to MaxDate.
<p>
Non-negative numbers only.
</dd>
<dt>
Languages</dt>
<dd>
The languages supported by the file.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The signature is searched for using the <a href="tref_91wl.htm">RegLocator table</a>, the <a href="tref_00o5.htm">IniLocator table</a>, the <a href="tref_771h.htm">CompLocator table</a>, and the <a href="tref_3azp.htm">DrLocator table</a>. This table's columns are generally not localized. If an author decides to search for products in multiple languages, then there can be a separate entry included in the table for each language.</p>
<p>&nbsp;</p>

<h1><a name="_msi_textstyle_table"></a>TextStyle Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The TextStyle table lists the different text styles used in the text controls.</p>
<p>
The TextStyle table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=22%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=22%></td>
<td width=44%></td>
<td width=14%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=22%>TextStyle</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=22%>FaceName</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=22%>Size</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=22%>Color</td>
<td width=44%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=14%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=22%>StyleBits</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
TextStyle</dt>
<dd>
Name of the style. This name is embedded in the texts to indicate a style change.</dd>
<dt>
FaceName</dt>
<dd>
A string indicating the name of the font used.
<p>
The string must be no more than 31 characters long.
</dd>
<dt>
Size</dt>
<dd>
The size of the font used. This is in the installer units. An installer unit is equal to one-twelfth of the height of the system font.
<p>
Non-negative numbers only.
</dd>
<dt>
Color</dt>
<dd>
A four-byte integer indicating the color of the string in the RGB format. 
<p>
The color value is specified in RGB format.

<p>
Red, green, and blue each have a range of 0-255. Blank signifies the default color.
</dd>
<dt>
StyleBits</dt>
<dd>
A combination of bits indicating the style of the string.
<p>
A combination of the following style bits.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=33%>Bit</th>
<th align=left width=67%>Style</th>
</tr>
<tr valign=top>
<td width=33%>0</td>
<td width=67%>Bold</td>
</tr>
<tr valign=top>
<td width=33%>1</td>
<td width=67%>Italic</td>
</tr>
<tr valign=top>
<td width=33%>2</td>
<td width=67%>Underline</td>
</tr>
<tr valign=top>
<td width=33%>3</td>
<td width=67%>Strike out</td>
</tr>
</table><br>

</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi_typelib_table"></a>TypeLib Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The TypeLib table contains the information that needs to be placed in the registry for the advertisement and registration of type libraries. </p>
<p>
The TypeLib table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=29%>Column</th>
<th align=left width=39%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=29%></td>
<td width=39%></td>
<td width=13%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=29%>LibID</td>
<td width=39%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Language</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Version</td>
<td width=39%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Description</td>
<td width=39%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Directory_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=29%>Feature_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Component_</td>
<td width=39%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=29%>Cost</td>
<td width=39%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
LibID</dt>
<dd>
The GUID that identifies the library.</dd>
<dt>
Language</dt>
<dd>
The language of the type library.
<p>
Non-negative numbers only.
</dd>
<dt>
Version</dt>
<dd>
The version of the library.
<p>
The major and minor versions are encoded in the two-byte integer with the minor version in the lower eight bits and the major version in the upper eight bits.
</dd>
<dt>
Description</dt>
<dd>
Description of the library.</dd>
<dt>
Directory_</dt>
<dd>
External key into the <a href="tref_6an9.htm">Directory table</a> that identifies the Help path for the type library. This column is ignored during advertising.
<p>
External key to column one of the Directory table.
</dd>
<dt>
Feature_</dt>
<dd>
External key into the Feature table specifying the feature to be advertised or installed for the type library to be operational.
<p>
External key to column one of the Feature table.
</dd>
<dt>
Component_</dt>
<dd>
External key into the Component table identifying the component belonging to Feature_ whose key file is the type library being advertised/ registered.
<p>
External key to column one of the Component table.
</dd>
<dt>
Cost</dt>
<dd>
The cost associated with the registration of the type library. This column is optional.
<p>
Non-negative numbers only.

</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_31ri.htm">RegisterTypeLibraries action</a> or the <a href="aref_8qb2.htm">UnregisterTypeLibraries action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi_uitext_table"></a>UIText Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The UIText table contains the localized versions of some of the strings used in the user interface. These strings are not part of any other table. The UIText table is for strings that have no logical place in any other table. </p>
<p>
The UIText table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Key</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Text</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Key</dt>
<dd>
A unique key that identifies the particular string. </dd>
<dt>
Text</dt>
<dd>
The localized version of the string.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Some controls use the UIText table as a source of strings. For information about which strings are required in this table for each particular control, see the individual controls in the <a href="href_2z6t.htm">User Interface Reference</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_upgrade_table"></a>Upgrade Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Upgrade table contains information on how the installer should perform an upgrade of a product and how to handle installations when related versions of the product are already installed.</p>
<p>
The Upgrade table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=25%>Column</th>
<th align=left width=42%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=25%></td>
<td width=42%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=25%>UpgradeCode</td>
<td width=42%><a href="tref_6b77.htm#_msi_guid">GUID</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>ProductVersion</td>
<td width=42%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>Operator</td>
<td width=42%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>Features</td>
<td width=42%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=25%>Property</td>
<td width=42%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
UpgradeCode</dt>
<dd>
This column contains a unique <a href="pref_7mux.htm">UpgradeCode property</a> representing a set of products that are related to the pending product upgrade. Products already installed and having this UpgradeCode may be removed and replaced by the pending upgrade or the current installation may be blocked.</dd>
<dt>
ProductVersion</dt>
<dd>
This is the version of the product that it to be compared to any related products that are already installed. Whether or not this version replaces an installed version of the product depends upon the evaluation of the Operator column.</dd>
<dt>
Operator</dt>
<dd>
This column contains an operator that changes the current installation dependent upon whether another version of the product is already installed. The following table lists the possible operations. To combine these operations, add their values and use the sum in the Operator column. For example, setting the Operator column to 3 specifies that the installation be blocked if a newer upgrade of the product is already installed. The type of the operator should be the same as the Type column of the CustomAction table.
<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=12%>Value</th>
<th align=left width=88%>Operation</th>
</tr>
<tr valign=top>
<td width=12%>0</td>
<td width=88%>If there is another version of the product already installed, then uninstall it.</td>
</tr>
<tr valign=top>
<td width=12%>1</td>
<td width=88%>If there is another version of the product already installed, then block the installation.</td>
</tr>
<tr valign=top>
<td width=12%>2</td>
<td width=88%>Check if the installed version of the product is greater than the ProductVersion column.</td>
</tr>
<tr valign=top>
<td width=12%>4</td>
<td width=88%>Check if the installed version of the product is less than the ProductVersion column.</td>
</tr>
<tr valign=top>
<td width=12%>8</td>
<td width=88%>Check if the installed version of the product equals the ProductVersion column.</td>
</tr>
<tr valign=top>
<td width=12%>16</td>
<td width=88%>If there is another version of the product already installed, then migrate the product settings from it.</td>
</tr>
</table><br>

</dd>
<dt>
Features</dt>
<dd>
The features listed in this column are removed from the installed product when installing a newer version of the product.</dd>
<dt>
Property</dt>
<dd>
The property in this column is set to the product code if the <a href="aref_4rse.htm">FindRelatedProducts action</a> finds any related products already installed. If more than one product is found, this property is set to a semi-colon delimited list of product codes.
</dd>
</dl>
<h4>Remarks</h4>
<p>
The Upgrade table is used by the <a href="aref_4rse.htm">FindRelatedProducts action</a>, <a href="aref_3u0e.htm">BlockInstall action</a>, <a href="aref_9a5q.htm">MigrateFeatureSettings action</a> and the <a href="aref_0omm.htm">RemoveOldProducts action</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi_verb_table"></a>Verb Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The Verb table contains command-verb information associated with file extensions that must be generated as a part of the product advertisement. Each row generates a set of registry keys and values. </p>
<p>
The Verb table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=26%>Column</th>
<th align=left width=41%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=26%></td>
<td width=41%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=26%>Extension_</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Verb</td>
<td width=41%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=26%>Sequence</td>
<td width=41%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Command</td>
<td width=41%><a href="tref_6b77.htm#_msi_formatted">Formatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=26%>Argument</td>
<td width=41%><a href="tref_6b77.htm#_msi_keyformatted">KeyFormatted</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Extension_</dt>
<dd>
The extension associated with the table row.
<p>
External key to column one of the <a href="tref_219h.htm">Extension table</a>.
</dd>
<dt>
Verb</dt>
<dd>
The verb for the command.</dd>
<dt>
Sequence</dt>
<dd>
The sequence that the commands should appear in. Only verbs for which the Sequence column is non-Null are used to prepare an ordered list for the default value of the shell key.</dd>
<dt>
Command</dt>
<dd>
The command text.</dd>
<dt>
Argument</dt>
<dd>
Value for the command arguments.
</dd>
</dl>
<h4>Remarks</h4>
<p>
This table is referred to when the <a href="aref_1epa.htm">RegisterExtensionInfo action</a> or the <a href="aref_738u.htm">UnregisterExtensionInfo action</a> is executed.</p>
<p>&nbsp;</p>

<h1><a name="_msi__columns_table"></a>_Columns Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The _Columns table is a read-only system table that contains the column catalog. All the columns for all tables are listed. You can query this table to find out if a given column exists.</p>
<p>
The _Columns table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Table</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Number</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Name</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Table</dt>
<dd>
The name of the table that contains the column.</dd>
<dt>
Number</dt>
<dd>
The order of the column within the table.</dd>
<dt>
Name</dt>
<dd>
The name of the column.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Because the _Columns table is a system table that cannot be modified through SQL queries, you cannot obtain the primary keys with the <a href="qref_0w8j.htm"><b>MsiDatabaseGetPrimaryKeys</b></a> function or the <a href="vref_1a1w.htm"><b>PrimaryKeys</b> method</a>.</p>
<p>
Only persistent columns are stored in the _Columns table. To determine if a temporary column exists one would need to create a view using a SELECT * statement against the table, then loop through all fields in a record returned by the <a href="qref_8vlb.htm"><b>MsiViewGetColumnInfo</b></a> function with the MSICOLINFO_NAMES option.</p>
<p>&nbsp;</p>

<h1><a name="_msi__required_table"></a>_Required Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The _Required table is a system table that contains the number of primary keys for all the tables in the database. It is only used during the database validation process.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Description</td>
<td width=40%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%></td>
<td width=19%>Y</td>
</tr>
<tr valign=top>
<td width=27%>KeyCount</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Table</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Value</td>
<td width=40%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Description</dt>
<dd>
Description of required value.</dd>
<dt>
KeyCount</dt>
<dd>
Number of primary keys (determines how to parse value string).</dd>
<dt>
Table</dt>
<dd>
Name of table.</dd>
<dt>
Value</dt>
<dd>
Required value.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi__sequence_table"></a>_Sequence Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The _Sequence table is a system table that lists the sequencing restrictions of all actions used in the installer database. Some actions in the installer have pre- and post-conditional actions. This table is used during the database validation process to ensure that all sequenced actions are in the correct order. Sequencing restrictions, if any, are listed in the individual action topics.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=27%>Column</th>
<th align=left width=40%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=19%>Nullable</th>
</tr>
<tr valign=top>
<td width=27%></td>
<td width=40%></td>
<td width=14%></td>
<td width=19%></td>
</tr>
<tr valign=top>
<td width=27%>Action</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>After</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Dependent</td>
<td width=40%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=14%>Y</td>
<td width=19%>N</td>
</tr>
<tr valign=top>
<td width=27%>Optional</td>
<td width=40%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=14%></td>
<td width=19%>N</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Action</dt>
<dd>
Name of action.</dd>
<dt>
After</dt>
<dd>
Boolean for whether action comes after Dependent action.</dd>
<dt>
Dependent</dt>
<dd>
Dependent action.</dd>
<dt>
Optional</dt>
<dd>
Boolean for whether dependent action is optional.
</dd>
</dl>
<p>&nbsp;</p>

<h1><a name="_msi__tables_table"></a>_Tables Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The _Tables table is a read-only system table that lists all the tables in the database. Query this table to find out if a table exists.</p>
<p>
The _Tables Table has the following column.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=22%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=14%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=22%></td>
<td width=44%></td>
<td width=14%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=22%>Name</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=14%>Y</td>
<td width=20%>N</td>
</tr>
</table><br>
<h4>Column</h4>
<dl>
<dt>
Name</dt>
<dd>
Name of one of the tables.
</dd>
</dl>
<h4>Remarks</h4>
<p>
Because the _Tables table is a system table that can not be modified through SQL queries, you cannot obtain the primary keys with the <a href="qref_0w8j.htm"><b>MsiDatabaseGetPrimaryKeys</b></a> function or the <a href="vref_1a1w.htm"><b>PrimaryKeys</b> method</a>.</p>
<p>&nbsp;</p>

<h1><a name="_msi__validation_table"></a>_Validation Table</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The _Validation table is a system table that contains the column names and the column values for all of the tables in the database. It is used during the database validation process to ensure that all columns are accounted for and have the correct values. This table is not shipped with the installer database.</p>
<p>
The _Validation table has the following columns.</p>
<table cellspacing=4 cols=4>
<tr valign=top>
<th align=left width=23%>Column</th>
<th align=left width=44%>Type</th>
<th align=left width=13%>Key</th>
<th align=left width=20%>Nullable</th>
</tr>
<tr valign=top>
<td width=23%></td>
<td width=44%></td>
<td width=13%></td>
<td width=20%></td>
</tr>
<tr valign=top>
<td width=23%>Table</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Column</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%>Y</td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>Nullable</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>N</td>
</tr>
<tr valign=top>
<td width=23%>MinValue</td>
<td width=44%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>MaxValue</td>
<td width=44%><a href="tref_6b77.htm#_msi_doubleinteger">DoubleInteger</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>KeyTable</td>
<td width=44%><a href="tref_6b77.htm#_msi_identifier">Identifier</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>KeyColumn</td>
<td width=44%><a href="tref_6b77.htm#_msi_integer">Integer</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>Category</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>Set</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
<tr valign=top>
<td width=23%>Description</td>
<td width=44%><a href="tref_6b77.htm#_msi_text">Text</a></td>
<td width=13%></td>
<td width=20%>Y</td>
</tr>
</table><br>
<h4>Columns</h4>
<dl>
<dt>
Table</dt>
<dd>
Used to identify a particular table. This key and the Column key form the primary key of the _Validation table.</dd>
<dt>
Column</dt>
<dd>
Used to identify a particular column of the table. This key and the Table key form the primary key of the _Validation table.</dd>
<dt>
Nullable</dt>
<dd>
Identifies whether or not the column may contain a Null value.
<p>
This column may have one of the following values.

<table cellspacing=4 cols=2>
<tr valign=top>
<th align=left width=14%>String</th>
<th align=left width=86%>Meaning</th>
</tr>
<tr valign=top>
<td width=14%>Y</td>
<td width=86%>Yes, the column may have a Null value.</td>
</tr>
<tr valign=top>
<td width=14%>N</td>
<td width=86%>No, the column may not have a Null value.</td>
</tr>
<tr valign=top>
<td width=14%>@</td>
<td width=86%>The column is a key column for the table, but it may have a Null value.</td>
</tr>
</table><br>

</dd>
<dt>
MinValue</dt>
<dd>
The minimum value allowed. May be the minimum value for an integer or the minimum value for a date or version string.
<p>
Non-negative numbers only.
</dd>
<dt>
MaxValue</dt>
<dd>
The maximum value allowed. May be the maximum value for an integer or the maximum value for a date or version string.
<p>
Non-negative numbers only.
</dd>
<dt>
KeyTable</dt>
<dd>
For an external key column, name of the external table to which the data must link. May be a list of tables separated by semicolons.</dd>
<dt>
KeyColumn</dt>
<dd>
For an external key column, column number in the table specified by KeyTable to which the data must link.
<p>
Range 1-32.
</dd>
<dt>
Category</dt>
<dd>
A category of string or data that defines the type of data contained in the column.
<p>
This string must be one of the types described in <a href="tref_6b77.htm">Column Data Types</a>. The validation table is used to ensure that the table entries are the correct types as specified by the Category column.
</dd>
<dt>
Set</dt>
<dd>
The set of possible values allowed, separated by semicolons. Most often used when dealing with enums.</dd>
<dt>
Description</dt>
<dd>
The description of the data that is stored in the column.

</dd>
</dl>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_database_access"></a>Database Access</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Because the installation database contains all the information about the installation of a product, the Microsoft  Windows  installer provides many standard features that enable the user to access, retrieve, and manipulate the information in the database tables. Database access is required to create a custom installation package.</p>
<p>
The material in this section is primarily for developers who want to write tools that create new installer packages and who therefore need detailed information about the installer's relational database. Complete installer packages are adopted by application developers as an efficient means to manage the installation of their applications. Some knowledge of the installation database is also useful to application developers and administrators who want to modify existing installer packages and installation processes using custom actions. For general information on the installer and component management technology, see <a href="over_2fjm.htm">About Windows Installer</a>.</p>
<p>
The installer has many standard features for database access. The <a href="qovr_5mlv.htm">About Database Access</a> section gives a general description of installer features providing table querying and manipulation capabilities. For situations that are not addressed directly by these standard access features, additional database access functionality can be created by using <a href="cact_5t2r.htm">Custom Actions</a>.</p>
<p>
The <a href="qovr_4x4j.htm">Accessing Databases</a> section describes common procedures used to get, open, and change information in a database table.</p>
<p>
The <a href="qref_9okl.htm">Database Access Reference</a> describes in detail all of the access functions available to manipulate the installation database. </p>
<p>&nbsp;</p>

<h1><a name="_msi_about_database_access"></a>About Database Access</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The standard database access features provided by the Microsoft  Windows  installer enable the user to customize the installation process to his own requirements. Many customizations require similar kinds of database access, the most common being the retrieval of information from the database, changing or adding information, and finally saving the changes. The following are lists of standard database access features that retrieve, change, and save information in the installation database. These features are implemented using procedures described in the <a href="qovr_4x4j.htm">Accessing Databases</a> section. </p>
<p>
<a href="qovr_8x0l.htm">Access Features That Retrieve Information From The Database</a></p>
<p>
<a href="qovr_8w11.htm">Access Features That Change The Database</a></p>
<p>
<a href="qovr_4v51.htm">Access Features That Save Changes To The Database</a></p>
<p>&nbsp;</p>

<h2><a name="_msi_access_features_that_retrieve_information_from_the_database"></a>Access Features That Retrieve Information From The Database</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> 
<ul>
<li>
Query a table using Structured Query Language (SQL) by <a href="qovr_9cxf.htm">Working with Queries</a> .</li>
<li>
Extract information from tables as text archives by <a href="qovr_4msn.htm">Importing and Exporting</a>.</li>
<li>
Read a particular record field by <a href="qovr_6rg3.htm">Working with Records</a>.</li>
<li>
Check the state of an installer feature or component by <a href="qovr_1vub.htm">Working with Features and Components</a>.</li>
<li>
Locate the source or target of a particular folder by <a href="qovr_3k37.htm">Working with Folder Locations</a>.</li>
<li>
Examine how the user interface appears to the user by <a href="qovr_7uw5.htm">Previewing the User Interface</a>.</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_access_features_that_change_the_database"></a>Access Features That Change The Database</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> 
<ul>
<li>
Instigate a sequence of actions that change the database by <a href="qovr_6ws3.htm">Running Actions</a>.</li>
<li>
Modify a table using Structured Query Language (SQL) by <a href="qovr_9cxf.htm">Working with Queries</a> .</li>
<li>
Enter information into a table as a text archive by <a href="qovr_4msn.htm">Importing and Exporting</a>.</li>
<li>
Control the installation by <a href="qovr_6tdf.htm">working with Installer Properties</a>.</li>
<li>
Create and set new records by <a href="qovr_6rg3.htm">Working with Records</a>. </li>
<li>
Perform database operations by <a href="qovr_2bsj.htm">Working with Transforms</a>. </li>
<li>
Combine the information in two databases by <a href="qovr_6lyr.htm">Merging Databases</a>.</li>
<li>
Modify an installer feature or component by <a href="qovr_1vub.htm">Working with Features and Components</a>.</li>
<li>
Change the target of a folder by <a href="qovr_3k37.htm">Working with Folder Locations</a>.</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_access_features_that_save_changes_to_the_database"></a>Access Features That Save Changes To The Database</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> 
<ul>
<li>
Save the changes made to database tables by <a href="qovr_6fjn.htm">Committing Databases</a>.</li>
</ul>
<p>&nbsp;</p>

<h1><a name="_msi_accessing_databases"></a>Accessing Databases</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Utilizing the standard database access features involves using the following procedures for obtaining a handle and accessing the installation database.  The <a href="qovr_5mlv.htm">About Database Access</a> section provides lists of standard access features that are provided by the installer with links to the appropriate procedures. The following is a list of the most common to use to access the database. Note that before working with a database you must first obtain a handle to it and then to save any changes you must commit the database.
<ul>
<li>
<a href="qovr_0hgl.htm">Obtaining A Database Handle</a></li>
<li>
<a href="qovr_9cxf.htm">Working with Queries</a></li>
<li>
<a href="qovr_6ws3.htm">Running Actions</a></li>
<li>
<a href="qovr_4msn.htm">Importing and Exporting</a></li>
<li>
<a href="qovr_6lyr.htm">Merging Databases</a></li>
<li>
<a href="qovr_2bsj.htm">Working with Transforms</a></li>
<li>
<a href="qovr_6rg3.htm">Working with Records</a></li>
<li>
<a href="qovr_6tdf.htm">Working with Installer Properties</a></li>
<li>
<a href="qovr_3k37.htm">Working with Folder Locations</a></li>
<li>
<a href="qovr_1vub.htm">Working with Features and Components</a></li>
<li>
<a href="qovr_7uw5.htm">Previewing the User Interface</a></li>
<li>
<a href="qovr_6fjn.htm">Committing Databases</a></li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_obtaining_a_database_handle"></a>Obtaining A Database Handle</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Before working with a database you must first obtain a handle to it. </p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To access information about an installer database</h5>
<ol>
<li>
You obtain a handle to the database in one of two ways:<ul>
<li>
If an installation is in progress, you get a handle to the active database by calling the <a href="qref_4e1x.htm"><b>MsiGetActiveDatabase</b></a> function. </li>
<li>
Otherwise, to open any specified database, call the <a href="qref_27tx.htm"><b>MsiOpenDatabase</b></a> function. </li>
</ul>
</li>
<li>
Once you have a database open, you can call a variety of functions to obtain information about the database or to manipulate the database. For example, you can:<ul>
<li>
Obtain a record that contains all primary keys of the specified database by calling the <a href="qref_0w8j.htm"><b>MsiDatabaseGetPrimaryKeys</b></a> function. </li>
<li>
Check the current state of a database by calling the <a href="qref_3iw5.htm"><b>MsiGetDatabaseState</b></a> function. With the <b>MsiGetDatabaseState</b> function, you can determine the read/write status for a database or if the handle is valid.</li>
</ul>
</li>
</ol>
<p>&nbsp;</p>

<h2><a name="_msi_committing_databases"></a>Committing Databases</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Changes made to the installation database are not written to the database until you call <a href="qref_3bxw.htm"><b>MsiDatabaseCommit</b></a>.</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To ensure changes made in a database are finalized</h5>
<ol>
<li>
You can check to see if a table will be written when you call <b>MsiDatabaseCommit</b> by calling <a href="qref_5244.htm"><b>MsiDatabaseIsTablePersistent</b></a>. </li>
<li>
Call the <a href="qref_3bxw.htm"><b>MsiDatabaseCommit</b></a> function to finalize changes to the database. </li>
</ol>
<p>
Changes made in a database are accumulated and are not reflected in the actual database until you call <b>MsiDatabaseCommit</b>. Temporary columns or rows are not committed to the database. When a database is closed, all changes made since the last <b>MsiDatabaseCommit</b> are automatically rolled back.</p>
<p>&nbsp;</p>

<h2><a name="_msi_importing_and_exporting"></a>Importing and Exporting</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
You can use the installer to import a text archive into an active database and also to export a database file to a text archive. This can be useful for text-based source control systems.</p>
<p>
To import a text archive into an active database, call the <a href="qref_59pw.htm"><b>MsiDatabaseImport</b></a> function.</p>
<p>
To export a database file to a text archive, call the <a href="qref_4qyc.htm"><b>MsiDatabaseExport</b></a> function.</p>
<p>&nbsp;</p>

<h2><a name="_msi_merging_databases"></a>Merging Databases</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
You can use the installer to add the information in one database into another database by performing a merge. <a href="over_2ysz.htm">Merges and Transforms</a> operate on an entire database, and a merge combines two databases into one. Merges are useful to development teams because they allow the installation database of large application to be divided into smaller parts and then recombined into the complete installation database later.</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To merge several component databases into a single complete database.</h5>
<ul>
<li>
Develop the partial component databases separately.</li>
<li>
Merge each component database into the main product database by calling the <a href="qref_5pd1.htm"><b>MsiDatabaseMerge</b></a> function.</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_transforms"></a>Working with Transforms</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Transforms greatly increase the flexibility of application installation by providing a way of recording changes to a database without altering the original database. Transforms are used extensively for upgrading and patching products. <a href="over_2ysz.htm">Merges and Transforms</a> can operate on entire databases.</p>
<p>
The following procedure describes a scenario in which a transform is used to localize a recent upgrade in the most efficient manner.</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To localize to French a recent upgrade of a product in English:</h5>
<ol>
<li>
Localize to French a snapshot of an English version 1.0 of an application. </li>
<li>
Develop the English version from version 1.0 to version 2.0. </li>
<li>
Create a transform from the English version 1.0 to the English version 2.0 by calling <a href="qref_29rh.htm">MsiDatabaseGenerateTransform</a>.</li>
<li>
Apply this transform to the French version 1.0 to obtain a French version 2.0 by calling <a href="qref_5tyl.htm">MsiDatabaseApplyTransform</a>. </li>
</ol>
<p>
Following the preceding procedure results in a French version that requires minimal work to bring it to French version 2.0. </p>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_queries"></a>Working with Queries</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Because the installer uses a relational database, there are functions for making Structured Query Language (SQL) queries to the database. The following procedure describes how to use SQL to query a database:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To query a database with SQL</h5>
<ol>
<li>
Open the view object, with the appropriate SQL statement, by calling the <a href="qref_5h9z.htm"><b>MsiDatabaseOpenView</b></a> function. <p>
A view object is the logical table created by applying a query to a set of tables. SQL queries must adhere to the <a href="qref_5j20.htm">SQL syntax</a> provided by the installer. This SQL statement can contain parameter markers that are not specified until the view object runs. 
</li>
<li>
Run the view object by calling the <a href="qref_8hgl.htm"><b>MsiViewExecute</b></a> function.</li>
<li>
Retrieve the next record from a view object by calling the <a href="qref_9b54.htm"><b>MsiViewFetch</b></a> function.</li>
<li>
Modify the view object by calling the <a href="qref_0gzd.htm"><b>MsiViewModify</b></a> function.<p>
You can also validate data with <b>MsiViewModify</b> by passing the appropriate flags. If <b>MsiViewModify</b> returns ERROR_INVALID_DATA from a validation request, the underlying data is corrupt. 
</li>
<li>
Obtain detailed error information on the view object by calling the <a href="qref_541e.htm"><b>MsiViewGetError</b></a> function.</li>
<li>
Close the view object by calling the <a href="qref_9fvp.htm"><b>MsiViewClose</b></a> function.</li>
</ol>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_records"></a>Working with Records</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The installer supplies functions that manipulate the records in an installation database. These functions can be used in conjunction with the functions described in <a href="qovr_9cxf.htm">Working with Queries</a> to make actual changes in a database. </p>
<p>
The following functions create or remove records.
<ul>
<li>
To create a new record for a database, call the <a href="qref_3v50.htm"><b>MsiCreateRecord</b></a> function.</li>
<li>
To clear data from a record, set each field to NULL by calling the <b>MsiRecordClearData</b> function.</li>
</ul>
<p>
The following functions fill specified fields of records:
<ul>
<li>
To set a record to an integer, call the <a href="qref_10vm.htm"><b>MsiRecordSetInteger</b></a> function. </li>
<li>
To set a record to a string, call the <a href="qref_5a07.htm"><b>MsiRecordSetString</b></a> function.</li>
<li>
To insert an entire file into a stream field, call the <a href="qref_4wq5.htm"><b>MsiRecordSetStream</b></a> function.</li>
</ul>
<p>
The following functions read values from specified fields of records:
<ul>
<li>
To read an integer value from a field, call the <a href="qref_1dma.htm"><b>MsiRecordGetInteger</b></a> function.</li>
<li>
To retrieve a string value, call the <a href="qref_202v.htm"><b>MsiRecordGetString</b></a> function.</li>
<li>
To obtain a stream, call the <b>MsiRecordReadStream</b> function.</li>
<li>
To determine if a particular field of a record is NULL, call the <a href="qref_1v58.htm"><b>MsiRecordIsNull</b></a> function.</li>
</ul>
<p>
The following functions are informational record functions:
<ul>
<li>
To get the number of fields a record contains, call the <a href="qref_8ulw.htm"><b>MsiRecordGetFieldCount</b></a> function.</li>
<li>
To get the size of a field, call the <a href="qref_6bj9.htm"><b>MsiRecordDataSize</b></a> function. The return value of <b>MsiRecordDataSize</b> is sensitive to the field type.</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_installer_properties"></a>Working with Installer Properties</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The installer uses a number of properties to control installation. A list of the properties can be found in the <a href="pref_3mp1.htm">Property Reference</a> topic.</p>
<p>
Functions that get installer properties:
<ul>
<li>
To obtain the current properties, call the <a href="qref_7u2h.htm"><b>MsiGetProperty</b></a> function.</li>
<li>
To obtain the current installation state, call the <a href="qref_8u05.htm"><b>MsiGetMode</b></a> function.</li>
<li>
To obtain the language for the current installation, call the <a href="qref_86xx.htm"><b>MsiGetLanguage</b></a> function.</li>
</ul>
<p>
Functions that set installer properties:
<ul>
<li>
To set properties, call the <a href="qref_56nt.htm"><b>MsiSetProperty</b></a> function.</li>
<li>
To set the installation state, call the <a href="qref_1d9h.htm"><b>MsiSetMode</b></a> function.</li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_running_actions"></a>Running Actions</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
You can use the installer functions to run specific actions or to instigate action sequences. These actions can be <a href="acts_4lmb.htm">standard actions</a>, which ship with the installer, or they can be <a href="cact_5t2r.htm">custom actions</a>. The following procedure describes how to run actions:</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To run an action sequence</h5>
<ol>
<li>
Run a sequence of actions defined in a table by calling the <a href="qref_6zad.htm"><b>MsiSequence</b></a> function. <p>
The installer queries the indicated table and runs each action if its conditional expression evaluates to TRUE. 
</li>
<li>
Check conditional expressions by calling the <a href="qref_6je6.htm"><b>MsiEvaluateCondition</b></a> function.</li>
<li>
Run the action by calling the <a href="qref_9woe.htm"><b>MsiDoAction</b></a> function. The action can be a standard action, a custom action, or a user interface dialog box.</li>
<li>
If an error occurred during the execution of this action, call the <a href="qref_163p.htm"><b>MsiProcessMessage</b></a> function. The installer then processes the error.</li>
</ol>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_folder_locations"></a>Working with Folder Locations</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
Use the following functions to find the source or target of a specified folder in the <a href="tref_6an9.htm">Directory table</a>:
<ul>
<li>
Obtain the path of the specified source folder by calling the <a href="qref_7g14.htm"><b>MsiGetSourcePath</b></a> function.</li>
<li>
Obtain the path of the specified target folder by calling the <a href="qref_05bc.htm"><b>MsiGetTargetPath</b></a> function. </li>
<li>
Change the target location for a folder with the <a href="qref_4wko.htm"><b>MsiSetTargetPath</b></a> function. </li>
</ul>
<p>&nbsp;</p>

<h2><a name="_msi_working_with_features_and_components"></a>Working with Features and Components</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
There are several functions that change the installation of product <a href="over_8p83.htm">components and features</a>. The following procedure describes how to change the features and components.</p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To change the installation of features and components</h5>
<ol>
<li>
Set the installation level for a component or feature by calling the <a href="qref_7yr0.htm"><b>MsiSetInstallLevel</b></a> function. <p>
Each feature in a package is assigned an installation level in the <a href="tref_0a91.htm">Feature table</a>. If the installation level of a feature is lower than the level set by <b>MsiSetInstallLevel</b>, the feature is selected for installation. After <b>MsiSetInstallLevel</b> is called, you can explicitly change whether a feature will be installed. 
</li>
<li>
Determine which states are available for a specified feature by calling the <a href="qref_3k4z.htm"><b>MsiGetFeatureValidStates</b></a> function. </li>
<li>
Obtain the disk space requirements for a specified feature and its child features by calling the <a href="qref_5ub8.htm"><b>MsiGetFeatureCost</b></a> function.</li>
<li>
Obtain the current state of a feature or component by calling the <a href="qref_3wmd.htm"><b>MsiGetFeatureState</b></a> function or the <a href="qref_47l1.htm"><b>MsiGetComponentState</b></a> function. </li>
<li>
Change the state of the feature or component with the <a href="qref_9ejp.htm"><b>MsiSetFeatureState</b></a> function or the <a href="qref_3s6d.htm"><b>MsiSetComponentState</b></a> function. </li>
</ol>
<p>&nbsp;</p>

<h2><a name="_msi_previewing_the_user_interface"></a>Previewing the User Interface</h2>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The installer stores all information about the <a href="hand_0alh.htm">user interface</a> in the tables of the installation database. To facilitate the design of the user interface the installer also provides a preview mode for viewing this information. The following procedure describes how to enable the user interface preview mode and display the current appearance of dialog boxes and billboards. </p>
<h5><img src="mk:@MSITStore:C:/Program Files (x86)/Microsoft Visual Studio/MSDN98/98VSa/1033/MSI.chm::/devdoc/good/msi/../../images/wedge.gif" border=0>&nbsp;&nbsp;&nbsp;&nbsp;To view the user interface in the preview mode:</h5>
<ol>
<li>
Enable the preview mode by calling the <a href="qref_4ek7.htm"><b>MsiEnableUIPreview</b></a> function. </li>
<li>
Display the particular dialog boxes by calling the <a href="qref_1tpj.htm"><b>MsiPreviewDialog</b></a> function.</li>
<li>
Display particular billboards by calling the <a href="qref_9s2s.htm"><b>MsiPreviewBillboard</b></a> function.</li>
</ol>
<p>
</p>
<p>&nbsp;</p>

<h1><a name="_msi_database_access_reference"></a>Database Access Reference</h1>
<p>
<span style=color:#FF0000>[This is preliminary documentation and subject to change.]</span> </p>
<p>
The material in this section is intended for developers who are writing their own setup programs and developers who want to learn more about the Microsoft  Windows  installer database tables. For general information on the installer, see <a href="over_2fjm.htm">About Windows Installer</a>.</p>
<p>
You can use the installer access functions to access the database and the installation process. These functions should only be used by custom installation actions and authoring tools. Some of the installer access functions require SQL query strings for querying the database. Queries must adhere to the installer <a href="qref_5j20.htm">SQL syntax</a>.</p>
<p>
This topic lists the installer database access functions by category.</p>

<h4><a name="_msi_general_database_access_functions"></a>General Database Access Functions</h4>
<p>
You can use the following general access functions in your application:</p>
<p>
<a href="qref_3bxw.htm"><b>MsiDatabaseCommit</b></a></p>
<p>
<a href="qref_0w8j.htm"><b>MsiDatabaseGetPrimaryKeys</b></a></p>
<p>
<a href="qref_5244.htm"><b>MsiDatabaseIsTablePersistent</b></a></p>
<p>
<a href="qref_5h9z.htm"><b>MsiDatabaseOpenView</b></a></p>
<p>
<a href="qref_4e1x.htm"><b>MsiGetActiveDatabase</b></a></p>
<p>
<a href="qref_27tx.htm"><b>MsiOpenDatabase</b></a></p>
<p>
<a href="qref_9fvp.htm"><b>MsiViewClose</b></a></p>
<p>
<a href="qref_8hgl.htm"><b>MsiViewExecute</b></a></p>
<p>
<a href="qref_9b54.htm"><b>MsiViewFetch</b></a></p>
<p>
<a href="qref_541e.htm"><b>MsiViewGetError</b></a></p>
<p>
<a href="qref_0gzd.htm"><b>MsiViewModify</b></a></p>

<h4><a name="_msi_database_management_functions"></a>Database Management Functions</h4>
<p>
You can use the following access functions to manage the database:</p>
<p>
<a href="qref_5zlb.htm"><b>MsiCreateTransformSummaryInfo</b></a></p>
<p>
<a href="qref_5tyl.htm"><b>MsiDatabaseApplyTransform</b></a></p>
<p>
<a href="qref_4qyc.htm"><b>MsiDatabaseExport</b></a></p>
<p>
<a href="qref_29rh.htm"><b>MsiDatabaseGenerateTransform</b></a></p>
<p>
<a href="qref_59pw.htm"><b>MsiDatabaseImport</b></a></p>
<p>
<a href="qref_5pd1.htm"><b>MsiDatabaseMerge</b></a></p>
<p>
<a href="qref_3iw5.htm"><b>MsiGetDatabaseState</b></a></p>

<h4><a name="_msi_record_processing_functions"></a>Record Processing Functions</h4>
<p>
You can use the following functions to process database records:</p>
<p>
<a href="qref_3v50.htm"><b>MsiCreateRecord</b></a></p>
<p>
<a href="qref_1l9d.htm"><b>MsiRecordClearData</b></a></p>
<p>
<a href="qref_6bj9.htm"><b>MsiRecordDataSize</b></a></p>
<p>
<a href="qref_8ulw.htm"><b>MsiRecordGetFieldCount</b></a></p>
<p>
<a href="qref_1dma.htm"><b>MsiRecordGetInteger</b></a></p>
<p>
<a href="qref_202v.htm"><b>MsiRecordGetString</b></a></p>
<p>
<a href="qref_1v58.htm"><b>MsiRecordIsNull</b></a></p>
<p>
<a href="qref_1vsd.htm"><b>MsiRecordReadStream</b></a></p>
<p>
<a href="qref_10vm.htm"><b>MsiRecordSetInteger</b></a></p>
<p>
<a href="qref_4wq5.htm"><b>MsiRecordSetStream</b></a></p>
<p>
<a href="qref_5a07.htm"><b>MsiRecordSetString</b></a></p>

<h4><a name="_msi_summary_information_property_functions"></a>Summary Information Property Functions</h4>
<p>
You can use the following functions with the summary information properties:</p>
<p>
<a href="qref_5dpq.htm"><b>MsiGetSummaryInformation</b></a></p>
<p>
<a href="qref_1ypl.htm"><b>MsiSummaryInfoGetProperty</b></a></p>
<p>
<a href="qref_4z5g.htm"><b>MsiSummaryInfoGetPropertyCount</b></a></p>
<p>
<a href="qref_65ys.htm"><b>MsiSummaryInfoPersist</b></a></p>
<p>
<a href="qref_9bax.htm"><b>MsiSummaryInfoSetProperty</b></a></p>

<h4><a name="_msi_installer_state_access_functions"></a>Installer State Access Functions</h4>
<p>
You can use the following functions to change or monitor the installer state:</p>
<p>
<a href="qref_86xx.htm"><b>MsiGetLanguage</b></a></p>
<p>
<a href="qref_7jhg.htm"><b>MsiGetLastErrorRecord</b></a></p>
<p