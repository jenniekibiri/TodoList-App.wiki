# LightHouse Report on [Competitors site](http://todolistme.net/)

![](https://i.imgur.com/ygdvy13.png)

- The site is Really slow because of the low performance score (falls below 90).

- Performance score being the most important score -google want fast sites for easier ranking hence fast site are necessary
# Performance
![](https://i.imgur.com/UZx2xpS.png)

## Metric performance
![](https://i.imgur.com/2573Szj.png)

## First contentful  paint 

- Google penalizes the slow sites.

- The white and grey screen are the load time 
- in our case they are four with google that is a bad practice 
- they want the user to know that something is happening  instead of thinking something is broken.

- feedback is always appreciated if stuff are working

## Time to interactive
- User want to read and interact with the content.

- getting the numbers down will improve the performance.

## How to improve the site performance
Taking note and fixing details provided by lighthouse.

![](https://i.imgur.com/3o4ApRM.png)

- The site uses png  instead of using jpeg or webp images provides better compression which means fast downloads and less data consumption
- The site is also slowed by unused JavaScript -removing the  unnecessary JavaScript in the code could increase the performance
- The site uses JavaScript library -jQuery which uses a lot of resources
- displayed on the site also contribute to slowing the site by introducing JavaScript 
- The site uses the http/1.1 protocol instead of http/2 protocol which has benefits over http/1.1
- Minifying JavaScript could also increase the performance
- Lighthouse also shows what the has been done right.

![](https://i.imgur.com/zLJjLE5.png)

# Accesibilty
![](https://i.imgur.com/YW6Q4oW.png)
- Accessibility is the concept of whether a product or service can be used by everyone.

- It is important that the Web be accessible to everyone in order to provide equal access and equal opportunity to people with disabilities.

 ![](https://i.imgur.com/k7wgh1r.png)

- Contrast - Background and foreground colors do not have a sufficient contrast ratio.
- Names and Labels -including labels, aria-roles and alt attributes which help the screen readers

### best Practices
![](https://i.imgur.com/JGsd5Md.png)

### Best practices not met by the site
Trust and the security 

- the site uses http instead of https

- the site also uses frontend library with security vulnerability

User Experience - the site serves images with low resolution

Best practices followed by the site:

![](https://i.imgur.com/RHXBI4f.png)

# SEO
![](https://i.imgur.com/Zc8CLMt.png)

- getting pages to rank higher in search engines such as Google
- What not met by the reports:

![](https://i.imgur.com/NicYhXG.png)

### SEO requirements met by the site:

![](https://i.imgur.com/101bJzh.png)

# publisher ads
![](https://i.imgur.com/lOJ30BK.png)

- To many ads can be bad for users and search engines.
- they can cause the site to get dragged down in resource calls, uncompressed image downloads, and excessive scripting.

![](https://i.imgur.com/tD5IpC5.png)

- Below is an image of the network tab showing resources consumed by the advertisements on the site.

![](https://i.imgur.com/k1e149X.png).

## Network Tab 
- This tab shows the time different resources take to load  and the memory used by each resource

from the image JavaScript files takes the most memory.

![](https://i.imgur.com/IO4Gx3Y.png)

# Todo-List Openclassrooms app.

![](https://i.imgur.com/2LUX6oT.png)

# Performance
 - The OC Todo-List app has great performance which is achieved reducing Time to interactive  and first contentful paint among others

   however we could remove render blocking resources  by minifying the css files.

# Accessibility 
- To improve the accessibility labels an names could be used to help screen readers 


# SEO
- To improve SEO we could add a viewport, add meta-description and use legible fonts.
Links in the app are crawlable and are descriptive

## Comparison of the two sites

Competitor site | Our Site
------------ | -------------
 ![Lighthouse-report](https://i.imgur.com/FI1Oxtt.png) | ![](https://i.imgur.com/2LUX6oT.png)
Our competitor's site has a low performance | Our site by Far has a great performance
-----------------------------------------------------------------------------------------
                   Ways to optimize performance of our site.


- Eliminate render-blocking resources 
- CSS is treated as a render blocking resource, which means that the browser won't render any processed content until the CSSOM is constructed.
 Make sure to keep your CSS lean, minify it, deliver it as quickly as possible, and use media types and queries to unblock rendering 





