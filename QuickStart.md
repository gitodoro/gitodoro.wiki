## Quick Start

### Prerequisites

* Node (v6.4.0+) and Npm (v3.10.3+)
* Sass (v3.4.22+)

----

#### Clone this repo and `cd` into it
```
git clone https://github.com/gitodoro/gitodoro.git && cd gitodoro
```

#### Install the dependencies

Using `yarn` (or `npm install` if you havn't started using `yarn` yet)
```
yarn
```

or

```
npm install
```

#### Create a `config.env` file

In the root with the following environment variables:

```
export GITHUB_CLIENT_ID=<client_id>
export GITHUB_CLIENT_SECRET=<client_secret>
export BASE_URL=http://localhost:3000
```

#### Run the build

Build the bundled files into the `build` directory by running:

```
npm run dist
```

#### Start the server:

```
npm start
```

#### The server should now be running on:

```
http://localhost:3000
```