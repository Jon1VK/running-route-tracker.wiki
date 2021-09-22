# HTML

`GET /` - Landing page

`GET /login` - Login page

`GET /register` - Register page

`GET /profile` - Root page for React App

# API Endpoints

## Runs

`GET /api/users/:user_id/runs?month=1&year=2021` - Returns all runs for the user filtered by month and year

Example response body
```
{
  runs: [
    {
      id: 1,
      distance: 5.0,
      duration: 1500,
      staticMapUrl: "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
      kmlFileUrl: "https://example.com/kmlFilePath",
      createdAt: TODO,
    },
    {
      id: 2,
      distance: 2.5,
      duration: 600,
      staticMapUrl: "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
      kmlFileUrl: "https://example.com/kmlFilePath",
      createdAt: TODO,
    },
    ...
  ]
}
```

`POST /api/runs` - Creates a new run

Example request data
```
{
  distance: 2.5,
  duration: 600,
  staticMapUrl: "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
  kmlFile: File,
}
```

`DELETE /api/runs/:id` - Deletes a run
