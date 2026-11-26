# Video Understanding

Lab pratico sul video understanding con i foundation model per il journal club [Trento Local Minimum](https://github.com/tlm-journalclub-org).

**Talk:** Foundation Models for Visual Understanding (Paolo Rota, DISI UniTN)  
**Ambiente:** Jupyter Notebook su Google Colab per sfruttare l'accelerazione GPU (T4)

Un video è una sequenza di immagini: tutto quello che sappiamo fare su un'immagine possiamo farlo frame per frame. Ma compaiono due problemi nuovi: **il costo** (quanti frame teniamo?) e **il tempo** (i modelli usano davvero l'ordine dei frame?).

---

## Struttura

| File | Contenuto | Colab |
|------|-----------|-------|
| `lab_video.ipynb` | Frame e token, CLIP zero-shot sulle azioni, la freccia del tempo, un VLM (Qwen) che guarda un video | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tlm-journalclub-org/VideoUnderstanding/blob/main/lab_video.ipynb) |

| # | Sezione | Domanda |
|---|---|---|
| 1 | Un video è una pila di immagini | Quanto costa un video in token? Quanto si somigliano i frame? |
| 2 | CLIP sul video, zero-shot | CLIP riconosce un'azione senza aver mai visto un video? |
| 3 | La freccia del tempo | Un modello capisce se un video va avanti o all'indietro? |
| 4 | Un VLM guarda un video | Qwen racconta il video? Se ne accorge se lo giriamo al contrario? |

**Dati:** un sottoinsieme di 10 classi di [UCF101](https://www.crcv.ucf.edu/data/UCF101.php) ([`sayakpaul/ucf101-subset`](https://huggingface.co/datasets/sayakpaul/ucf101-subset), ~170 MB), scaricato in automatico dal notebook.  
**Modelli:** [`openai/clip-vit-base-patch32`](https://huggingface.co/openai/clip-vit-base-patch32) e [`Qwen/Qwen3.5-2B`](https://huggingface.co/Qwen/Qwen3.5-2B), da HuggingFace.

---

## Setup

### Opzione A
1. Cliccare sul pulsante "Open in Colab" per aprire il notebook in Google Colab
2. Selezionare il runtime **T4 GPU** da Colab
3. Eseguire il notebook

### Opzione B — VSCode + (optional) GPU Colab

È possibile eseguire i notebook direttamente in VSCode usando le GPU gratuite di Google Colab, senza aprire il browser.

1. Installare l'estensione **Colab** dal marketplace di VSCode
2. Aprire il notebook `.ipynb`
3. In alto a destra, cliccare su **Select Kernel → Existing Jupyter Server**
4. Scegliere **Connect to Google Colab** e autenticarsi con il proprio account Google
5. Selezionare il runtime **T4 GPU** da Colab

In questo modo si lavora nell'editor locale con la GPU hostata da Google.

---

## Crediti

Ispirato al Lab 4 del corso *Foundation Models* di Paolo Rota (UniTN).
