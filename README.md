Cheque Signature Verifier (Siamese + ORB fallback)
=================================================

This package ships a Flask application that performs real offline signature verification.
It will **use a trained Siamese model** if you place the file at `server/models/siamese.h5`.
If no model is present it will **fall back to ORB feature matching**, which works offline
and provides reasonable results for many cases (but less accurate than a trained Siamese network).

Requirements:
- Python 3.13.5
- pip

Quick start (Windows):
1. Unzip and open PowerShell in the package root
2. cd server
3. Run: .\start_app.bat
   (If your Python executable is 'py', edit start_app.bat and replace 'python' with 'py')
4. Open http://localhost:5000

Postman:
- POST http://localhost:5000/verify (form-data)
  - cheque (file)
  - reference (file)
Response JSON:
{'similarity': 85.23, 'match': true, 'method':'siamese' or 'orb', 'extracted_url':'/uploads/...' }

To enable Siamese model (recommended for best accuracy):
- Provide a trained Keras model file at: server/models/siamese.h5
- The verifier expects the model to accept two grayscale 150x150 inputs and output a distance scalar.
- You can train using your internal dataset and the included train_siamese.py as starting point.

Security notes:
- Runs entirely offline.
- For bank deployment run behind internal reverse proxy/HTTPS and add authentication.

