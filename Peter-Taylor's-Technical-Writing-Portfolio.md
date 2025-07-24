# Welcome!

Hello, and welcome to my technical writing portfolio! I'm Peter Taylor and I've been a programmer writer, content developer, technical writer, and software engineer for over thirty years. I've worked on a wide range of products, projects, and technologies. This wiki is a comprehensive, but not complete sample of the projects I've worked on.

## ByteDance/TikTok

At ByteDance/TikTok, I'm the lead Senior Technical Writer for the [TikTok Shop API](https://partner.tiktokshop.com/docv2/page/tts-developer-guide). TikTok Shop is an e-Commerce platform within TikTok that allows Sellers to set up a TikTok Shop and partner with TikTok influencers to sell products via short-form video. The TikTok Shop API is used to create connectors to e-Commerce platforms such as Shopify or Salesforce, as well as integrations for logistics and shipping providers. When I joined the team, the documentation was in need of reorganization and rewriting to bring it up to industry standards. 

When I joined the team in 2024, the API documentation had grown organically with no single owner, resulting in a large, unorganized, and sometimes confusing set of documents. To help me learn the TikTok Shop REST API and its resources, I created a knowledge graph using the [resource description framework](https://en.wikipedia.org/wiki/Resource_Description_Framework) to map out which API concepts were documented, where they were documented, and identify gaps in the content. I created a content plan to fill the gaps, and I'm now working through that plan to rewrite and reorganize existing content and add new content where necessary.

I'm currently working on a set of [integration guides](https://partner.tiktokshop.com/docv2/page/67da496835f1b904aea9f063) organized by API data domain. The integration guides are a deep dive on the use cases for each API. I also own validating the API call flows, and to do this I've created a sample React client in Typescript. I've replicated our most common customer implementation and created a mock REST API using [express](https://www.npmjs.com/package/express) to store secrets such as client secrets, access tokens, and refresh tokens. The sample client application makes requests of the mock REST API, the mock REST API calls the TikTok Shop API, the mock REST API formats the data received from the TikTok Shop API and responds to the sample client application.

## Amazon Ads

I was the Lead Programmer Writer for the [Amazon Ads API](https://advertising.amazon.com/API/docs) from 2019-2024. When I joined the team, the API was a small project that exposed eight RESTful resources for a single advertising program. As the API grew to almost 900 RESTful resource across 14 advertising programs. I wrote hundreds of pages of documentation about onboarding to the API, authentication and authorization, how to use the API, and API references. The original API references were all hand-written in markdown by the gateway engineers, and I converted them by hand to Swagger/OpenAPI specifications so they could be rendered using [swagger-ui](https://github.com/swagger-api/swagger-ui).

Selected works:

* When I joined the team, our customers had the most difficulty with [developer onboarding](https://web.archive.org/web/20180808111505/http://advertising.amazon.com/API/docs/guides/account_setup). I [expanded the content and restructured it into a learning path](https://advertising.amazon.com/API/docs/en-us/guides/onboarding/overview), laying out the discrete steps and decision points.
* Authorization and authentication was the second hurdle our customers had to get over. The content when I joined the team was a [single document](https://web.archive.org/web/20180808111505/http://advertising.amazon.com/API/docs/guides/authorization) that our customers struggled with, so I expanded and [restructured the content into a learning path](https://advertising.amazon.com/API/docs/en-us/guides/get-started/overview) to make it easier to follow.

This was the Amazon Ads Developer Portal when I joined the team: 

&nbsp; &nbsp; <img src="https://github.com/ptaylor9999/technical_writing_portfolio/blob/main/images/Screenshot%202025-03-04%20142653.png?raw=true" height=50% width=50% />

&nbsp;

And this is the Amazon Ads Advanced Tool Center five years later under my leadership:

&nbsp; &nbsp; <img src="https://github.com/ptaylor9999/technical_writing_portfolio/blob/main/images/IMG_2248.PNG?raw=true" height=30% width=30%/><img src="https://github.com/ptaylor9999/technical_writing_portfolio/blob/main/images/IMG_2249.PNG?raw=true" height=30% width=30%/><img src="https://github.com/ptaylor9999/technical_writing_portfolio/blob/main/images/IMG_2250.PNG?raw=true" height=30% width=30%/>

## Microsoft - Patterns and Practices - Azure Customer Advisory Team (CAT)

I joined the Patterns and Practices team in Azure CAT in 2016 as a Content Developer creating content for the [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/). The Patterns and Practices team had previously been in the Engineering Excellence organization and its charter was to teach customers about design patterns and best practices. When the team moved to Azure CAT, the charter transformed into developing design patterns for the cloud (Azure) and best practices for implementing architectures. 

* [Enterprise BI with SQL Data Warehouse and Azure Data Factory](https://aka.ms/EnterpriseBISQLDW)
* [Stream Processing with Databricks - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/data/stream-processing-databricks)
* [Azure building blocks - Azure Resource Manager template library](https://github.com/Azure/template-building-blocks/wiki)

I also created several videos:

### Enterprise BI with SQL Data Warehouse and Azure Data Factory explainer video

I wrote the script, created the Powerpoint presentation, presented the video, and filmed the video myself in Microsoft Studio's self-service video suite.

&nbsp; &nbsp; [![IMAGE ALT TEXT](http://img.youtube.com/vi/yqh1yqwGS7g/0.jpg)](http://www.youtube.com/watch?v=yqh1yqwGS7g)

### What is Microsoft Azure explainer video

This was the first in a proposed series of videos intended for an IT Pro audience to teach them basic concepts about cloud computing. I wrote, directed, produced, and edited this video. The only part of this video I didn't do was the animation and the voiceover.

This is one of the most-viewed videos on the Azure YouTube channel with nearly 800,000 views.

&nbsp; &nbsp; [![IMAGE ALT TEXT](http://img.youtube.com/vi/KXkBZCe699A/0.jpg)](http://www.youtube.com/watch?v=KXkBZCe699A)

## Microsoft - Patent Group, Intellectual Property & Licensing

In 2006, I changed careers completely and joined the Patent Group within Law and Corporate Affairs (now Corporate, External, and Legal Affairs). I was one of three Patent Engineers, hired to learn to write and prosecute software patents. I wrote 3-4 patents per months for nearly two years, and prosecuted hundreds of patents. While I was being mentored on patent drafting and prosecution, my primary subject areas were Microsoft Office and Developer Division technologies.

## Microsoft .Net SDK Team

In 2004, I was actually the software development manager for the engineering team that built the content management and publishing system for Internet Explorer 5 and .Net Frameworks 1.0. But I did write a [blog for MSDN](https://web.archive.org/web/20050312121336/http://blogs.msdn.com/petertaylor/) that discussed how the system worked. 

## Microsoft Internet Explorer 5 Team

I was hired as a full time employee (FTE) in January 2000. I was a programmer writer working on dynamic HTML (DHTML) for Internet Explorer 5. However, my first project on the team was filling in for another programmer writer to write the [DirectPlay](https://github.com/ptaylor9999/technical_writing_portfolio/wiki/DirectX-8.0-%E2%80%90-DirectPlay-Documentation) documentation for DirectX 8.0. DirectPlay was a new technology to enable network gaming on LANs and the Internet.  