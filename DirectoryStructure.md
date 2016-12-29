    ├── build   <---- bundled files (`sass` and `rollup`)
        ├── index.html
        ├── bundle.js
        └── main.css
    ├── src
        ├── api   <---- Server
            ├── app.js   <---- server logic
            └── start.js   <---- server entry point
        └── public  
            ├── js   <---- all front end js
                └── index.js   <---- entry point for `rollup`
            └── styles   <---- all sass
                └── base.scss   <---- entry point for `sass`
    ├── test   <---- Follows the same folder structure as `src`
    ├── README.md
    ├── package.json
    └── ...