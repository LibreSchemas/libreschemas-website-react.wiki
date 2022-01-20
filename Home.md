# LibreSchemas Website using React Next.js Wiki
The LibreSchemas project is a collection of Free and Open Source Software (FOSS), under various Copyleft licenses, that are designed to help those who identify as Neurodivergent. Libre means being “free, having liberty, at liberty” in Spanish and French. The mission of the LibreSchemas project is to create and make FOSS that the Neurodiverse community finds helpful as well as making it accessible for the community to new learn skills and contribute for the benefit of all Neurodiverse people. More information about LibreSchemas can be found at [LibreSchemas.org](https://libreschemas.org/).

## Getting started with LibreSchemas Website using React Next.js
This is the source code for the LibreSchemas website located at [LibreSchemas.org](https://libreschemas.org).  To run an instance locally to edit follow these steps:
1. You need to download and install a copy of [Node.JS](https://nodejs.org/) on MacOS or Windows.  We would recommend you install the LTS (Long Term Support) version. 
2. We recommend you download and install [GitHub Desktop](https://desktop.github.com/) to checkout this repository. Read the [GitHub Desktop Documentation](https://docs.github.com/en/desktop).  You could also download a Zip of this repository.
3. You need to open a Command Window in Windows or Terminal for Mac. For Windows: Press Windows+R to open “Run” box. Type “cmd” and then click “OK” to open a regular Command Prompt. Mac: Open Finder, Go to Application, Utilities and Click on Terminals.
5. You will need to become familiar with using the [Command line](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Command_line) interface.  You need to go to the directory where **libreschemas-website-react** is installed (Git checkout) or unzipped. This involves typing `cd YourDirName` etc..
6. The first command you need to run in the **libreschemas-website-react** directory is:
`npm install`
This installs all the packages listed in the `package.json` file into `node_modules` (We are using Node.JS).  All these packages come from [NPM](https://www.npmjs.com).
7. Start a local dev server for the app with: `npm run dev`.  This will load the web server and it's location should be listed in the command window.  This is usually `https://localhost:3000`. If you open your browser at this location you should see the same as the instance of this running on [https://libreschemas.org](https://libreschemas.org).
8. If you open your **libreschemas-website-react** (the root directory) in a code editor like Microsoft Visual Studio Code you will find the source code of all the pages in the `pages` directory. In the `components` directory are the files that hold the layout together such as `header.tsx` and `footer.tsx`. The public directory contains the assets like images and favicon.

## Encountering errors or functionality not working as expected
You will sometimes have to debug your app to find out why is it not working.  The [React Documentation](https://reactjs.org/docs/getting-started.html) and [Next.JS Documentation](https://nextjs.org/docs/getting-started) are helpful in learning and fixing issues. The app also uses the packages [React-Bootstrap](https://react-bootstrap.github.io/) which is derived from [Bootstrap](https://getbootstrap.com/) to enable a responsive layout in the web browser (Mobile, Tablet and Desktop).

Googling error messages can also show posts from helpful sites like [Stackoverflow](https://stackoverflow.com/) where others encounter similar problems to you. It can sometimes be trial and error but this is how you grow confidence and build experience. Taking regular breaks can be beneficial as well.

## Volunteers needed
LibreSchemas is maintained by volunteers and requires more volunteers to maintain this repository.  If you are interested in learning the skills above or are already proficient then please read [Contributing](https://www.libreschemas.org/contributing) and [Contact Us](https://www.libreschemas.org/contact-us) to get involved.
