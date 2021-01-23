The following architecture decisions were made, for reasons as provided.

### Dynamic Content
The term website is generally associated with static content whereas the term 'web app' generally contains more dynamic content. The term 'web app' will be used here.

Web apps are cheaper and faster to build but they are less flexible and cannot be functionally enriched with architectural or tooling changes. As flexibility is important, it was decided that react.js, a platform with a fully-fledged development language that support dynamic content will be used for choice for all web appliation development.

### Server-Side Rendition (SSR)
Node.js-based development platforms are SSR by definition, as the HTML is generated on the server before being sent to the browser client. This is unlike client-side rendering (CSR) where it is generated in the browser. There are several benefits of SSR, including that the generation process is much quicker, and the dependency on specific browsers with CSR-capability is eliminated.

### Single Page Applications (SPAs)
These applications only have one page that is scrollable. Information is displayed in the main pane which is scrollable if needed to fit in all the information. The menu, which is either across the top in a menu bar or to the left in a side panel, does not scroll. This type of web application has become more popular in recent times. When the application content is spread over many pages, the user may have to wait for the server and network to respond with each page switch. With SPA apps, the user merely scroll to the required information.

### Responsive Web Design (RWD)
With responsive web design, the page content automatically re-adjusts itself when the web app window is resized, the screen resolution is changed, or a device with a smaller or larger screen is used.

### Components
React.js components are used for two levels of components: structural components (header, sidebar, content), and content components that mainly contain text, but could also, at a future date, contain dynamic content. The rationale behind component usage is potential reuse in future webapps, especially if custom webapps will be built for clients. Reuse reduces the time to structure a web app and eliminates 're-inventing the wheel' at the content component level. Finally, components ease maintenance as it adheres to the principle of 'high cohesion and loose coupling'.

### Code structure and management
The 'repository' is the laptop folder level corresponding to a github repository, and therefore the level at which a 'git push' occurs. Folder names at this level end with '-repo'. folder contains the .git repository. Each repo can contain multiple webapp folders, the level where npm commands are executed, such as 'npm init', 'npm start' and 'npm build'. Each webapp folder contains its own 'public', 'src', and (eventually) 'build' folders.
The Music Theory Tuition web app is at this level.

### Data Management
The certificates displayed in the credentials section of the web app constitutes 'data'. These PDF documents are stored in the folder of the MAC laptop that is backed up to Google Drive (gdrive) with the Google Backup and Sync app. The path to them is backedup/music/MUSIC-WEBAPP-DOCS on gdrive. The documents are 'shared' on gdrive, and the public links are used in the react.js code.

The benefit of this design is that any changes made to the data on the laptop are immediately seen on the deployed application.