Sample Redux state on the frontend

```javascript
{
  runs: {
    ids: [1, 2],
    entities: {
      1: {
        id: "1",
        distance": "5.0",
        duration": "1500",
        staticMapUrl": "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
        KMLFileUrl": "https://example.com/kmlFilePath",
        createdAt": "TODO",
      },
      2: {
        "id": "2",
        "distance": "2.5",
        "duration": "600",
        "staticMapUrl": "https://maps.googleapis.com/maps/api/staticmap?staticMapGeneratorQuery",
        "KMLFileUrl": "https://example.com/kmlFilePath",
        "createdAt": "TODO",
      },
    }
  }
}
```