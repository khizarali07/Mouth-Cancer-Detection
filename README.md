# Mouth Vision

Mouth Vision is a Next.js interface for oral health screening. It includes account pages, image and questionnaire workflows, a chatbot, and admin views for reviewing users and messages. Prediction results depend on the separate Flask API and its model files.

This project is a screening demo. Its output is not a medical diagnosis.

## Run locally

Use Node.js 20 or newer.

```bash
npm ci
npm run dev
```

Next.js prints the local URL. Run `npm run build` for a production build and `npm run lint` to check the source.

## Configuration

The contact route reads `SENDER`, `PASSWORD`, and `TO` from the server environment. Add them to `.env.local` for local email testing and configure the same names in the deployment environment. Keep the sender password server-side.

The prediction API is served by the companion Mouth Cancer backend. Its chatbot also needs the backend's `HUGGING_FACE_TOKEN`.

## Model evaluation

The image classifiers have the following reported results:

| Model | Evaluation split | Accuracy | Precision | Recall | F1 score |
| --- | --- | ---: | ---: | ---: | ---: |
| Mouth image model | Final evaluation | 0.8429 | 0.8026 | 0.8971 | 0.8472* |
| Biopsy image model | Test set | 0.9985 | 0.9985 | 0.9985 | 0.9985* |

*F1 is derived from the reported precision and recall rounded to four decimal places. The model files are served by the companion [Mouth Cancer API](https://huggingface.co/spaces/khizarali07/Mouth-Cancer-Backend). Evaluation sample counts and protocol are not documented in the available model files.
