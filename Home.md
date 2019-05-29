To install locally:
```bash
git clone https://github.com/whiskersocial/whisker-api.git
cd whisker-api
npm install
npm run build
npm start
```

`.env` options:
* `MONGO_URL`: MongoDB connection string
* `PORT`: what port this will run on, defaults to 5000
* `JWT_SECRET`: secret used for JWT generation
