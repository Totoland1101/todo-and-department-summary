# To-do list and department summary

Two small TypeScript projects built for a coding challenge.

![The to-do list, with items counting down in the fruit and vegetable columns](docs/app.png)

| Folder | What it is | Built with |
|---|---|---|
| [`frontend/`](frontend) | A to-do list that sorts items into fruit and vegetable columns, then sends each one back after five seconds | React 18, TypeScript, Vite |
| [`backend/`](backend) | An API that reads users from dummyjson.com and groups them by department | Express, TypeScript, Jest |

## Run it

The two projects run separately.

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173
```

```bash
cd backend
npm install
npm run dev      # http://localhost:3000/users/department-summary
npm test
```

Each folder has its own README with more detail.
