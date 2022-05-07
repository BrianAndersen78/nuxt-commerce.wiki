A short before-first-meeting brainstorm for the nuxt-commerce project.

We are building a commerce frontend for multible backend systems. To start with, we will focus our effort on building the core front, and a single modular connection to WP/WooCommerce backend. 

The project should be able to run on edge servers. ( Netlify, Cloudflare etc. )

## The project is divided in 4 parts. 

### The template engine/system. 
* _written in tailwind?_
* Templates should be dynamic, with our standard template as fallback/default. 
* Template must handle SEO and schema, maybe via "header" component.
* Checkout should handle gift cards and delivery options.

### The data layer. 
Holding all data objects, and binding the template engine to the backend connector.
* _These dataobjects should be written in ts?_  
* _Where is data located?_
* _How do we handle stock and reservations?_

### The WP/WooCommerce connector.
* A relative simple connector, handling the connections to Woo API 

### A WordPress plugin/theme 
* Handling any layout customization options.
* modifying WP for headless use.
* We should consider removing menu items for pages/posts to remove any confusion for end users.
* _Do we need cocart?_ 

## Monetization
Although main project is and always will be open source, there is a number of possibilities to explore for later monetization.
* Simple hosting of backend/frontend ( many projects uses the term cloud hosting )
* Setup of complete system for end user
* Selling a AI-controlled product recommendation service

