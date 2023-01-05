### Contributing 
coming soon

### Deployment
Vimo uses [Google Cloud Run](https://cloud.google.com/run) as a hosting platform. Both the frontend end and the backend are deployed as individual services in Cloud Run. 

```bash
# Deploy the backend
cd neuronal_motifs/server
gcloud run deploy vimo-server --source . --allow-unauthenticated
```

```bash
# Deploy the frontend
cd neuronal_motifs/client
gcloud run deploy vimo-client --source . --allow-unauthenticated
```
If successful, the app is available under https://vimo-client-3jagpvnfya-uc.a.run.app