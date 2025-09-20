# my-drive-face
# Reconhecimento Facial – Colab (MTCNN + MobileNetV2 + KNN)

Projeto simples de **detecção** e **reconhecimento** de faces no Google Colab:

- **Detecção**: [MTCNN] (caixas nos rostos)  
- **Embeddings**: `MobileNetV2` (pré-treinada no ImageNet, `pooling='avg'`)  
- **Classificação**:
  - Se houver **subpastas por pessoa** no Drive → **KNN** (k=3) com o **nome da pasta** como rótulo  
  - Se houver **apenas uma pasta** com imagens → usa **centróide** + **similaridade do cosseno**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<seu-usuario>/<seu-repo>/blob/main/notebook.ipynb)

---

## 1) Estrutura dos dados (Google Drive)

Coloque suas imagens no Drive. Funciona de dois jeitos:

### (A) Uma pasta por pessoa (recomendado)
