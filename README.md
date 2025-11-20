# Face Recognition Service

*Goal*: Design and implement an end-to-end Face Recognition Service (FRS) that detects faces in CCTV frames, extracts embeddings, and recognizes identities from a small gallery. The service must be production-ready as a microservice (FastAPI + Docker) and tuned for CPU inference.


## Todo

### Data Prep
- [ ] Collect dataset (WIDER FACE + VGGFace2/MS-Celeb or my own gallery)
- [ ] Make train/val split
- [ ] Do face cropping
- [ ] Apply 5-point alignment
- [ ] Normalize images

### Face Detection
- [ ] Set up RetinaFace/YOLO detector with pretrained weights
- [ ] Add NMS + confidence threshold
- [ ] Calculate precision/recall on a small validation set

### Embeddings
- [ ] Load ArcFace/AdaFace/FaceNet model
- [ ] (Optional) Fine-tune on gallery
- [ ] Generate embeddings and save them in a DB with metadata

### Matching
- [ ] Implement cosine/L2 similarity search
- [ ] Add threshold + top-K matching
- [ ] (Optional) Build FAISS index

### FastAPI Microservice
- [ ] Create `/detect` endpoint
- [ ] Create `/recognize` endpoint
- [ ] Create `/add_identity` endpoint
- [ ] Create `/list_identities` endpoint
- [ ] Add Dockerfile + requirements.txt

### Optimization
- [ ] Convert model to ONNX/TorchScript
- [ ] Benchmark CPU latency + FPS
- [ ] Improve post-processing (face quality check, NMS tuning)

### Evaluation
- [ ] Report precision/recall
- [ ] Report top-1 and top-5 identification accuracy
- [ ] Measure CPU latency
- [ ] List failure cases + how to handle them

### Final Deliverables
- [ ] Complete repo (code + notebooks + Dockerfile)
- [ ] Docker build instructions / image
- [ ] Short PDF/MD report
- [ ] API documentation (Swagger/Postman)
- [ ] (Optional) Demo video/GIF






