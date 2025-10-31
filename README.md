This project was deployed in huggingface spaces - https://huggingface.co/spaces/bhavikhpatelhf/en-to-de-translator

# English to German Neural Translator  

A Flask + SocketIO web server for real-time **English → German** text translation using a **custom transformer-based neural machine translation (NMT) model** trained on large-scale bilingual corpora.  
Includes interactive WebSocket logging for live process updates and GPU acceleration with PyTorch.

---

## Overview  

This system translates English text into fluent, context-aware German using a **Transformer encoder-decoder architecture** built and fine-tuned from scratch.  
The translation pipeline includes:
1. Tokenization of input text  
2. Contextual encoding using self-attention layers  
3. Sequence generation using beam search decoding  
4. Post-processing and detokenization into natural German text  
5. Real-time progress updates via WebSocket  

---

## Features  

- Flask REST API + WebSocket-based real-time translation logs  
- Transformer-based sequence-to-sequence translation model  
- GPU acceleration with PyTorch for fast inference  
- Layer normalization, positional encoding, and attention visualization  
- Modular design separating model inference from server logic  
- Supports cross-origin frontends via Flask-CORS  
- Streamed logs for transparency and debugging  

---

## Tech Stack  

**Frameworks:** Flask, Flask-SocketIO, Flask-CORS  
**Deep Learning:** PyTorch  
**Libraries:** Transformers, NumPy, TorchText  
**Frontend:** HTML + CSS + JavaScript
