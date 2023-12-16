https://github.com/GCU-PET/flask.git

# YOLOv8 Training
<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/3b4e0901-849e-45cd-a018-3f9e2336ad16" width="50%" height="50%"/> <br/>
Initially, Yolo8n was used, and it was trained with epoch=100.

<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/6706f91a-a32e-47b4-99cd-b003df55dea2" width="50%" height="50%"/> <br/>
The second used YOLO8m, and was trained with epoch=300.

<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/c7cbd253-f8aa-4fd4-9bf0-bc5019e71602" width="50%" height="50%"/> <br/>
The third used YOLO8n, and was trained with epoch=100.

I tried to make a model with better accuracy by making them learn several times.


# YOLOv8 Predict
<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/e676ca54-58ed-4d3d-9dcc-71a30f87edab" width="50%" height="50%"/> <br/>
The learned YOLO model is used in the Flask server. The image received from Node.js is analyzed for posture using YOLO, and the analyzed value is returned to Node.js.

```python
@app.route("/upload", methods=["POST"])
```
Send a request to the Flask server using the '/upload' endpoint.

```python
res_json = json.loads(results[0].tojson())
```
Information such as class name and class number for the detected box is returned in json form.

