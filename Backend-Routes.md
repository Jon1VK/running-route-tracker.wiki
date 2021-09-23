# HTML

`GET /` - Landing page

`GET /login` - Login page

`GET /register` - Register page

`GET /profile` - Root page for React App

# API Endpoints

## Runs

`GET /api/runs?month={month}&year={year}` - Returns all runs of the current user filtered by month and year

Example response body
```json
{
  "runs": [
    {
      "id": "1",
      "distance": "5.0",
      "duration": "1500",
      "staticMapUrl": "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
      "KMLFileUrl": "https://example.com/kmlFilePath",
      "createdAt": "TODO",
    },
    {
      "id": "2",
      "distance": "2.5",
      "duration": "600",
      "staticMapUrl": "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
      "KMLFileUrl": "https://example.com/kmlFilePath",
      "createdAt": "TODO",
    },
  ]
}
```

`POST /api/runs` - Creates a new run for current user

Example request data
```javascript
{
  distance: 2.5,
  duration: 600,
  staticMapUrl: "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
  KMLFile: generatedKMLFile,
}
```

`DELETE /api/runs/:id` - Deletes a run
