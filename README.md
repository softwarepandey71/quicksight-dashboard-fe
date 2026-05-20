(Angular QuickSight UI)

# 📊 QuickSight Frontend (Angular)

Angular UI for AWS QuickSight dashboard embedding with dynamic region filtering.

---

# 🚀 Tech Stack

- Angular 16+
- TypeScript
- QuickSight Embedding SDK
- HttpClient

---

# ⚙️ Features

- Dynamic region selector
- Embed AWS QuickSight dashboard
- Live dashboard reload on region change
- Embedded iframe-style rendering

---

# ▶️ Run Project

```bash
npm install
ng serve



---

# 🔗 Backend Integration

```typescript
getEmbedUrl(region: string) {
  return this.http.post<any>(
    'http://localhost:8080/api/embed-url',
    { region }
  );
}


Dashboard Embedding

const embeddingContext = await createEmbeddingContext();

await embeddingContext.embedDashboard({
  url: response.embedUrl,
  container: document.getElementById('dashboardContainer'),
  width: '100%',
  height: '700px'
});

Region Filter

Supported regions:

west
east
north
all

Each selection reloads dashboard dynamically.
