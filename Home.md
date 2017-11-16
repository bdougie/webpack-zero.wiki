Webpack is build tool for modern web applications. When webpack bundles your application, it recursively builds a dependency graph that includes every module your application needs. From this graph it then packages all of those modules into one or more bundles.

This concept of module bundling is not unique to webpack, but its approach has help it take the spot as the most popular build tool for bundling your application. Part of this is to do with the React community adopting webpack pretty early on in its life and creating more awareness the idea of bundle Singe Page Apps into static assets. At the 2016 Chrome Dev Summit, Addy Osmani shared a remarkable revelation showing webpack usage amongst devs who use a build tool to bundle their projects, webpack owns 83% of that pie. I suppose you can say webpack has the cake and eats it too. 

![](https://d2mxuefqeaa7sj.cloudfront.net/s_6C52E34C351224F33CA7850D2D802587DC56DED6F00E804B1E1B2454768600E1_1510699591777_Screenshot+2017-11-14+14.45.53.png)


Now that webpack has found its way into a large of amount of boilerplates and CLI generated templates that provide little to no configuration and learning needed. Templates are great but there is a lot of value with understanding the underlying tools, which is why I am going walk you through how to get webpack up and running in a React application by confidently using just the webpack-cli and nothing more. 

Staring webpack from scratch
![](https://media.giphy.com/media/3jI8ZR6CKhu3S/giphy.gif)


The follow tutorial will use npm to manage dependencies, please make sure you have it installed on your environment before you begin. Please be sure to confirm you are using npm 5 and node 8 or later. 

I recently made scones from scratch and it was a mind opening experience. I added cold butter and to flour and it felt wrong, but at the end of that experience I had a tasty scone. The following might feel weird and I am going to ask you to trust me because at the end of this we are going to have a fully baked and production ready React application from scratch.

Open up your terminal or equivalent command line prompt and create a folder called webpack-from-scratch move into that newly created directory.


    mkdir webpack-from-scratch && cd webpack-from-scratch

Because we are using npm, we can initialize a JavaScript project using the following. The `-y` flag is to pass through the prompts asking you details about the project we do not answers to and to be honest, we might never have the answers to those 😃 .


    npm init -y

We can now install webpack, remember you should be using npm 5 for this which saves references of dependencies (like webpack) to you package-lock.json. 


    npm install webpack