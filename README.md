# PratibimbAI

**Interactive 3D lessons in a Flutter app.** PratibimbAI renders a lesson as a 3D model or a scene assembled from simple shapes. A student can rotate the scene to inspect a structure from another angle.

The mobile client sends network and data saver preferences with the question. The renderer runs inside a WebView, so a response can arrive before the engine is ready. The [scene controller](mobile/lib/services/scene_controller.dart) queues commands until the bridge reports readiness.

## Run the renderer first

Use a recent Node.js LTS release and npm at the repository root. The [welcome scene](src/types/schema.ts) is bundled with the renderer. No model API key is needed for this step.

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. Run `npm run build` to package the renderer as `dist/index.html`. The [Vite configuration](vite.config.ts) inlines the scripts and styles for the mobile WebView.

## Trace a lesson through the app

```mermaid
flowchart TD
  A[Question and connection preferences] --> B[Visualization API]
  B --> C[GLB model URL]
  B --> D[Procedural scene]
  C --> E[Flutter command queue]
  D --> E
  E -->|Bridge ready| F[WebView]
  F --> G[React Three Fiber scene]
```

| Step | Source |
| --- | --- |
| Read connection settings and submit a request | [Processing screen](mobile/lib/screens/processing_screen.dart) and [HTTP client](mobile/lib/services/api_service.dart) |
| Decode the model or scene response | [Result model](mobile/lib/models/visualize_result.dart) |
| Queue commands and check the required scene fields | [Scene controller](mobile/lib/services/scene_controller.dart) |
| Receive messages and draw the scene | [Web bridge](src/hooks/useBridge.ts) and [renderer](src/components/UniversalScene.tsx) |

### Android build

With Flutter and the Android toolchain installed, build the renderer first. From the project root in a POSIX shell, copy its output to the path loaded by the [Flutter app](mobile/lib/main.dart).

```sh
mkdir -p mobile/assets/www
cp dist/index.html mobile/assets/www/index.html
cd mobile
flutter pub get
flutter build apk --release
```

### API integration

The Flutter client sends requests to `/visualize` on its configured service. The [Python example](backend/main.py) in this repository exposes `/v1/visualize`. To use another server, check the base URL, route and response fields in the HTTP client and result model first.

Run the example on its own in an isolated Python environment from the repository root.

```sh
cd backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Open [the API documentation](http://localhost:8000/docs) to inspect the routes. The optional Google model integration reads `GOOGLE_API_KEY` from the server environment.

## Scene blueprint

The [TypeScript definitions](src/types/schema.ts) describe the scene format. A sphere can represent a planet, a ring can mark an orbit, and a set of cylinders can connect atoms. The example below illustrates the shape of the data. Replace the placeholder asset URL and choose a concrete light type before rendering.

```json
{
  "meta": {
    "name": "Scene Name",
    "description": "Description",
    "gpu_status": "active"
  },
  "environment": {
    "skyColor": "#0f0a1a",
    "fogDensity": 0.02,
    "bloomIntensity": 1.5,
    "ground": true,
    "groundColor": "#1a1a2e"
  },
  "lights": [
    {
      "type": "directional|point|ambient|spot",
      "color": "#ffffff",
      "intensity": 1.5,
      "position": [10, 15, 10],
      "castShadow": true
    }
  ],
  "assets": [
    {
      "id": "model-1",
      "url": "https://example.com/model.glb",
      "pos": [0, 0, 0],
      "scale": [1, 1, 1]
    }
  ],
  "primitives": [
    {
      "id": "sphere-1",
      "type": "sphere",
      "args": [1, 32, 32],
      "transform": {
        "pos": [0, 2, 0],
        "rot": [0, 0, 0],
        "scale": [1, 1, 1]
      },
      "material": {
        "color": "#6366f1",
        "metalness": 0.8,
        "roughness": 0.2,
        "emissive": "#4f46e5",
        "emissiveIntensity": 0.5
      },
      "animate": {
        "rotation": [0, 0.5, 0],
        "float": true,
        "floatIntensity": 0.3
      }
    }
  ]
}
```

### Supported Primitives

| Type | Args |
|------|------|
| `box` | `[width, height, depth]` |
| `sphere` | `[radius, widthSegments, heightSegments]` |
| `cylinder` | `[radiusTop, radiusBottom, height, radialSegments]` |
| `cone` | `[radius, height, radialSegments]` |
| `torus` | `[radius, tubeRadius, radialSegments, tubularSegments]` |
| `capsule` | `[radius, length, capSegments, radialSegments]` |
| `dodecahedron` | `[radius, detail]` |
| `octahedron` | `[radius, detail]` |
| `tetrahedron` | `[radius, detail]` |

## Geometry examples

Build complex objects from simple primitives:

| Object | Composition |
|--------|-------------|
| **Heart** | 2 spheres (top lobes) + 1 inverted cone (bottom point) |
| **Tree** | 1 cylinder (trunk) + 3 stacked cones (foliage) |
| **Snowman** | 3 stacked spheres (decreasing size) |
| **House** | 1 box (base) + 1 pyramid cone (roof) |
| **Atom** | 1 sphere (nucleus) + 3 torus rings (orbits) + spheres (electrons) |
| **Robot** | Boxes (body, head) + spheres (eyes, joints) + cylinders (limbs) |

## Example API routes

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Health check |
| `/v1/visualize` | POST | Main synthesis endpoint |
| `/v1/search?query=tree` | GET | Search for GLB models |
| `/v1/demo/{name}` | GET | Get pre-built demo scenes |
| `/v1/validate` | POST | Validate a blueprint |

### Request a scene

```bash
curl -X POST http://localhost:8000/v1/visualize \
  -H "Content-Type: application/json" \
  -d '{"query": "a glowing crystal heart", "style": "stylized", "complexity": "medium"}'
```

## License

MIT License. Built for educational purposes.
