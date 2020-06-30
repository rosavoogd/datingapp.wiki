# Deployment research

I started out with watching this video by [The Coding Train](https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20) about Web Application Deployment using either **Glitch** or **Heroku**. The video was very informative and explained the differences between the two deploy methods. 

Seeing how he used **Glitch** was pretty interesting. You could use Glitch as an in browser code editor, share your projects with others and it looks inviting too. It's very useful to start writing your project when you're just starting and then deploying it too.
However, since we're working as a team of it would not be useful to code inside Glitch. 

**Heroku** has its own CLI, so deploying and creating the app using the CLI is possible. It's a container-based cloud Platform as a Service (PaaS). Developers use Heroku to deploy, manage and scale modern apps. I believed that it had a nice and clear interface and explanation of how to install and use it. 

**DigitalOcean** had a nice website and showed what it did, a cloud based program but I couldn't really find out what it was, especially if I didn't know about deploying before. There was some explanation but it had some pretty difficult words for me to understand, like preconfigured 1-Click Apps, LAMP, Docker, terms I didn't know. This made me think it was a bit to advanced for what I needed to achieve.
Also I would have to pay to use it.  

After looking at these three methods I decided Heroku was the best fit for me. I also asked my teammates and Heroku was something they both knew about, so if I had a problem they would be able to help me fix it.

# Installing Heroku 

To install Heroku I stayed at The Coding Train's video. He had a simple and visual explanation of how to install Heroku in the CLI. I also looked at the documentation that Heroku provided for their users. With some simple steps I had Heroku installed and connected to the github code. I created a Heroku account and logged in with the CLI. I checked the remotes and started adding the code to Heroku with `git push heroku master`. 

This was all very easy to do and eventually it gave me a link to our app. However when it did not work I used `heroku logs --tail` to check for errors and did get an error at this step. _The H10 error._ 

I tried deciphering this error but it was a lot of text mixed together and I didn't know where to look. 
I asked my team, Rowin replied and told me some things I could try to change. I changed the script in the package.json multiple times, eventually figuring out it had to be: `"scripts": {`
   `"start": "node index.js"`
} and I added the Config Vars to Heroku on my account. This took about an hour and after finding an article about the H10 error we figured out that we also had to add an engine in the package.json: `"engines": {`
   `"node": "12.11.1"`
   `}` 

But this still did not work, Rowin told me I had to allow access from everywhere in MongoDB, otherwise Heroku could not access my database. This fixed the problem and the app was online!

# Further research into Heroku

On your Heroku Dashboard you can see the apps that you've deployed. It shows you the name, coding language and region. If you have a bunch of apps deployed you can also favorite some to show up on the top of the list. 

![Screenshot 2020-06-30 at 13 20 48](https://user-images.githubusercontent.com/60507750/86120414-9098fd80-bad4-11ea-8db0-f76201422996.png)

When selecting your app you get an overview of your latest activity, collaboration activity, dynos and add-ons.

![Screenshot 2020-06-30 at 13 29 24](https://user-images.githubusercontent.com/60507750/86121189-df936280-bad5-11ea-976d-2c08cd5c8330.png)

To open your app it simply opens a new tab and runs your app their on a link like https://pet-connect.herokuapp.com/

At the Access tab you can add collaborators from your team
and in the settings you can configure vars, add buildpacks, add domains, transfer ownership, turn maintenance mode on and off and delete the app.  
![Screenshot 2020-06-30 at 13 26 52](https://user-images.githubusercontent.com/60507750/86121064-ab1fa680-bad5-11ea-8658-c0c2c371c795.png)

![Screenshot 2020-06-30 at 13 31 46](https://user-images.githubusercontent.com/60507750/86121421-40229f80-bad6-11ea-830f-c82d36c525ec.png)

Heroku also offers multiple products on their platform. 

## Heroku Platform

![Screenshot 2020-06-30 at 13 41 47](https://user-images.githubusercontent.com/60507750/86122074-73196300-bad7-11ea-91be-71e6037170ce.png)

### Heroku Runtime

This service runs your apps inside dynos - smart containers on a reliable runtime environment. 
Developers deploy their code that they wrote in Node.js, Java, PHP, Python, Go, Ruby, Scala or Clojure to a system which produces an app that's ready to be executed.  It's always up-to-date because they monitor, patch and upgrade the system and language stacks regularly. Heroku Runtime keeps apps running without any extra manual intervention. 

### Heroku Developer Experience (DX) 

DX is an appcentric approach to software delivery, so that developers can focus more on creating and delivering their applications without having to worry or be distracted by servers or infrastructure. You're able to deploy directly from Git, GitHub or CI systems. The Heroku Dashboard makes it easy to manage your app and add a greater visibility into the performance. 

### Data Services and Ecosystem

Heroku Elements lets developers extend their apps with **Add-ons**, customize with **Buildpacks** and jumpstart their project with **Buttons**.

The **Heroku Elements** Marketplace provides a simple way for developers to add easily integrated technical solutions that support all of the stages of app development so they can get their app up and running quickly and efficiently. 
There's complex services to enhance the Heroku Platform even more, tools to better your workflow, packaged code to be deployed with a single click and more. The elements are partly created and managed by Heroku and partly contributed by others such as ecosystem partners, open source communities and individual developers. 

Developers are able to use 175+ different **Add-ons** in categories such as Logging, Monitoring, Data Stores, User Management, Security, Messaging and much more. This gives them easy access to extended functionality and centralized control.

A **Heroku Buildpack** is a set of easily modifiable scripts that install dependencies and compile your source code so that your app can run on the Heroku Platform. These Buildpacks extend the generic build system of Heroku ato support a specific language or framework. There's eight official buildpacks provided for popular languages and you can easily make your own buildpack or you can choose 2000+ more that are supported by fellow independent developers.

**Heroku Buttons** is a bundle of source code with a set of instructions that allow you to automatically configure and deploy your app. Button deploys your code from a particular repository without leaving the browser. You can use buttons to deploy open source projects, create repeatable templates for common tasks, or allow others to preview your app. 

### Heroku Operational Experience (OpEx)

OpEx is a key component of the Heroku Platform. It helps with troubleshooting of common issues and customizing their ops experience to identify and address negative trends in their application health quicker. 
A set of tools is provided to alert you if something goes wrong. 
Application metrics, Threshold Alerting, and Autoscaling are some of the added features you can get access to without extra costs.

### Security and Compliance 

There's a lot of entrusted sensitive data on Heroku and to protect this data Heroku performs audits and maintains multiple compliances regularly to strengthen the trust with their users. 

## Heroku Data Services

### Heroku Postgres

PostgreSQL is a popular worldwide relational database management system. For millions of developers PostgreSQL is their top choice to drive application health and decision making. Heroku's integration of managed data services provides a seamless approach to building solid applications. There's tools to help unleash your data's potential like Forking and Dataclips.
The data is also kept safe with Continuous Protection, Rollback and automated health checks. 

### Heroku Redis

![Screenshot 2020-06-30 at 13 45 47](https://user-images.githubusercontent.com/60507750/86122357-018de480-bad8-11ea-821b-8e77e573fd4f.png)

Redis is the world's most popular key-value data store. Redis lets you gain greater visibility into performance. It has operational expertise on running large scale data stores and high availability when it comes to application uptime.

### Apache Kafka on Heroku

![Screenshot 2020-06-30 at 13 43 15](https://user-images.githubusercontent.com/60507750/86122181-a6f48880-bad7-11ea-82e2-0027321b3692.png)

Apache Kafka is a commit log for fast communication between producers and consumers using message based topics. 
There's events everywhere, like user activity, log events and  telemetry from embedded devices and mobile phones. Kafka helps you take control of high volume events in your application for a better user experience. Kafka's pull based communication model also reduces back pressure on key services. This service lets you rethink the relationship between data, time and operations in your application.

## Heroku Enterprise 

Heroku Enterprise is mostly used by larger companies/enterprises. It provides features that large companies need like Support for modern open source languages, smart containers, elastic runtime, trusted application operations, continuous integration and delivery and leading platform tools. It's helpful for when you're collaborating as a team, it helps you keep control and manage your organization's development process. 

## Heroku Private Spaces 

![Screenshot 2020-06-30 at 13 42 18](https://user-images.githubusercontent.com/60507750/86122114-84fb0600-bad7-11ea-9ef1-347c4cb7e28a.png)

Heroku Private Space is part of Heroku Enterprise, it's a network isolated group of apps and data services with a dedicated runtime environment in any geographical region you'd like. You're app gets enterprise-grade secure network topologies. It's private, powerful and has a great performance.

## Heroku Connect

![Screenshot 2020-06-30 at 13 46 38](https://user-images.githubusercontent.com/60507750/86122437-208c7680-bad8-11ea-9887-4d50a48bf323.png)


Heroku Connect makes it easy to share data between your Salefront deployment and Heroku Postgres. It's easily configurable and has an API to automate creation, maintenance and monitoring of sync operations.

## Heroku Shield

Shield offers additional security features needed for building high compliance applications. It can be used to build app for regulated industries like healthcare, financial services or life sciences. It's available as an additional package within Heroku Enterprise

## Heroku Teams

With Heroku Teams you can manage teams and people and use collaboration tools with delegated administration and centralized billing. You can assign people permissions and roles and easily add new members 

### Conclusion

Heroku has a lot of different kinds of services to offer a wide variety of users, companies, individual developers, students and more. It's a great deployment application, especially for developers with a little experience. It's easy to install because heroku instructs you step by step and the Heroku dashboard is very user friendly and easy to understand. 

#### Sources

>The Coding Train. (2019). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20

>Andriana, R. (2019, 1 juni). A quick guide on how to deploy your first Node.js app. Geraadpleegd op 15 juni 2020, van https://medium.com/swlh/quick-nodejs-deploy-guide-dbe836811c3e

>DigitalOcean – The developer cloud. (z.d.). Geraadpleegd op 15 juni 2020, van https://www.digitalocean.com/

>Cloud Application Platform | Heroku. (z.d.). Geraadpleegd op 15 juni 2020, van https://www.heroku.com/

>Glitch: The friendly community where everyone builds the web. (z.d.). Geraadpleegd op 15 juni 2020, van https://glitch.com/

> Eagles, L. (2020, 29 april). Causes of Heroku H10-App Crashed Error And How To Solve Them. Geraadpleegd op 15 juni 2020, van https://dev.to/lawrence_eagles/causes-of-heroku-h10-app-crashed-error-and-how-to-solve-them-3jnl#:%7E:text=This%20error%20is%20thrown%20if,App%20crashed%20error%20code%20message.

>Cloud Application Platform | Heroku. (z.d.). Geraadpleegd op 30 juni 2020, van https://www.heroku.com/

