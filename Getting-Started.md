## Creating the Solution :

**Setup Your Development Environment**

 > The following tools should be installed on your development machine:

- An IDE (e.g. [Visual Studio](https://visualstudio.microsoft.com/vs/)) that supports [.NET 8.0+](https://dotnet.microsoft.com/en-us/download/dotnet) development.

- [Node v16 or v18](https://nodejs.org/en)

- [Yarn v1.20+ (not v2)^1](https://classic.yarnpkg.com/en/docs/install#windows-stable) or npm v6+ (already installed with Node)

- [ABP CLI](https://docs.abp.io/en/abp/latest/CLI) (command line interface that is used to automate some common tasks for ABP based solutions)

>  **Note:** Please check if you have access to Raaghu Portal with your Admin before proceeding ahead.

## Install the Raaghu CLI
Raaghu CLI is a command line interface that is used to automate some common tasks for Raaghu based solutions.

### You need to install the CLI using the following command:
````bias
dotnet tool install -g Waiin.Raaghu.Cli
````
````bias
dotnet tool install --global Waiin.Raaghu.Cli
````
### If you've already installed, you can update it using the following command:
````bias
dotnet tool update -g Waiin.Raaghu.Cli
````
````bias
dotnet tool update --global Waiin.Raaghu.Cli
````
### Creating the React Solution :

````bias
raaghu create --React
````
## Running the Storybook:

1. Install Node Module: Use **npm run install-all** to install the required Node.js modules for your project.
````bias
npm run install-all
````
2. Run the Storybook: Execute **npm run storybook** to start the Storybook development server.
````bias
npm run storybook
````
3. Build Storybook: Generate a production build of Storybook using **npm run build-storybook**.
````bias
npm run build-storybook
````
4. Check the npm package: Build your project using **npm run build**, which typically compiles your code and assets for deployment.
````bias
npm run build-storybook
````
## Running the Pages:

1. Using a tool named "raaghu" to create 
````bias
raaghu create --React
````
2. Running an npm command to install dependencies 
````bias
npm run install -all
````
3. Running the pages using following command:
````bias
npm run pages
````
![b1ef5ed6-dec0-45eb-93af-68017dfeab78](https://github.com/Wai-Technologies/raaghu-react/assets/157368672/9282eaaf-f9ef-49b3-b303-8bc622750341)
