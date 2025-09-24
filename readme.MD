HOW TO SETUP:

step 1: download the flickrr8k dataset and save in the same dir
step 2: python -m venv .venv
step 3: .venv\Scripts\activate
step 4: pip install -r requirements.txt


How it works
Feature Extraction (CNN)
You take each image and pass it through a pre-trained InceptionV3 model (a type of Convolutional Neural Network).
This converts the image into a feature vector, which is a numerical summary of what’s in the image.

Text Processing (Tokenizer)
Captions (sentences describing images) are turned into numbers using a tokenizer, so the model can understand them.
You also pad captions so all sequences have the same length.

Sequence Model (LSTM/Caption Model)
You feed the image features and the previous words in the caption into a language model.
The model predicts the next word in the caption step by step until it generates a complete sentence.

Training the Model
You train the model on a dataset of images and their captions.
You use techniques like early stopping and learning rate scheduling to improve training.

Caption Generation
Greedy Generator: Picks the most likely word at each step to form a caption.
Beam Search Generator: Keeps multiple possible sequences and chooses the one that looks best overall — usually gives more accurate and natural captions.

Evaluation (BLEU Score)
You compare the captions your model generates with the actual human-written captions.
BLEU score is a metric that tells how close your generated caption is to the real captions.

Visualization
You can randomly pick images, show them, and display:
The actual captions
The greedy generated caption
The beam search generated caption
BLEU scores for comparison