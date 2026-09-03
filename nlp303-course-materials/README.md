# NLP303 Course Materials

Notebooks adapted/curated for teaching an NLP course (NLP 303) — text sentiment lexicons, embeddings, NER/POS tagging, speech-to-text, chatbot pipelines, table QA, story generation. Many are adaptations of well-known public tutorials assembled for classroom use rather than original research.

## Notebooks

| Notebook | What it does | Key libraries | Runtime |
|---|---|---|---|
| [`AFINN_Dictionary_Method.ipynb`](./AFINN_Dictionary_Method.ipynb) | Source: <br> Caren, N.( 2019, 1 May). Word Lists and Sentiment Analysis.[Blog post].https://nealcaren.org/lessons/wordlists/ <br><br> Nie... | `afinn`, `pandas` | Colab |
| [`Conversational_Chatbot_Pipeline.ipynb`](./Conversational_Chatbot_Pipeline.ipynb) | Inspiration from Cheng, R.(2021, 21 Jan). Conversational AI Chatbot with Pretrained Transformers Using Pytorch. | `transformers` | Colab |
| [`Copy_of_Detect_fake_news.ipynb`](./Copy_of_Detect_fake_news.ipynb) | Source: singularity014, (2020, 16 Jul). Detectfakenews.ipynb [Software].Github. | `bert`, `collections`, `datetime`, `google`, `json`, `math` | Colab |
| [`Copy_of_SiameseBERT_SemanticSearch.ipynb`](./Copy_of_SiameseBERT_SemanticSearch.ipynb) | Source: Macêdo, D. (2020,4 Oct). Sentence Embeddings using Siamese BERT-Networks.[Source code]. https://github.com/dlmacedo/starter-acade... | `scipy`, `sentence_transformers` | Colab |
| [`EleutherAI_(gpt_neo).ipynb`](./EleutherAI_(gpt_neo).ipynb) | EleutherAI (gpt neo) | `transformers` | Colab |
| [`Empath_lexical_categories.ipynb`](./Empath_lexical_categories.ipynb) | Empath is a tool for analyzing text across lexical categories (similar to LIWC), and also generating new lexical categories to use for an... | `empath` | Colab |
| [`Generate_Genre_Based_Stories.ipynb`](./Generate_Genre_Based_Stories.ipynb) | Source: Vadrevu, P. (2020, 29 Aug). Generate Fresh Movie Stories for your Favorite Genre with Deep Learning. | `IPython`, `transformers` | Colab |
| [`Goal_oriented_bot_in_DeepPavlov.ipynb`](./Goal_oriented_bot_in_DeepPavlov.ipynb) | Source: (https://colab.research.google.com/github/deepmipt/DeepPavlov/blob/master/examples/gobotextendedtutorial.ipynb). | `deeppavlov`, `json`, `pprint` | Colab |
| [`Happy_Mother’s_Day_From_President_Obama_MozillaDeepSpeech.ipynb`](./Happy_Mother’s_Day_From_President_Obama_MozillaDeepSpeech.ipynb) | Speech Recognition with DeepSpeech | `IPython`, `os` | Colab |
| [`NER_with_spaCy_and_transformers.ipynb`](./NER_with_spaCy_and_transformers.ipynb) | Adapted from: Briggs, J. (2021, 12 May). NER With Transformers And spaCy.[Software code]. Towards Data Science. https://towardsdatascienc... | `spacy` | Colab |
| [`Named_Entity_Recognition_(spaCy).ipynb`](./Named_Entity_Recognition_(spaCy).ipynb) | Source: Walsh, M. (2021).Named Entity Recognition. | `collections`, `en_core_web_sm`, `pandas`, `spacy` | Colab |
| [`Named_Entity_Recognition_with_Long_or_Many_Texts(spaCy).ipynb`](./Named_Entity_Recognition_with_Long_or_Many_Texts(spaCy).ipynb) | Source: Walsh, M. (2021).Named Entity Recognition. | `IPython`, `collections`, `en_core_web_sm`, `math`, `pandas`, `re` | Colab |
| [`Neuro_Symbolic_AI_for_Visual_Question_Answering_Sort_of_CLEVR.ipynb`](./Neuro_Symbolic_AI_for_Visual_Question_Answering_Sort_of_CLEVR.ipynb) | Laddagiri, B. (2020). Neuro-Symbolic AI for Visual Question Answering. | `PIL`, `cv2`, `data_generator`, `dlib`, `json`, `numpy` | Colab |
| [`ParlAI_Tutorial_(concise).ipynb`](./ParlAI_Tutorial_(concise).ipynb) | <img src="https://parl.ai/docs/static/img/parlai.png" width="700"/> | `parlai` | Colab |
| [`Part_of_Speech_Tagging_(SpaCy).ipynb`](./Part_of_Speech_Tagging_(SpaCy).ipynb) | Source: Walsh, M. (2021). Introduction to cultural analytics: data, computation & culture. https://melaniewalsh.github.io/Intro-Cultural-... | `collections`, `pandas`, `spacy` | Colab |
| [`Random_Story_Generators.ipynb`](./Random_Story_Generators.ipynb) | Adapted from: Singh, R. (2021, 11 Feb). Beginner Python Projects: Build a Simple Random Story Generator. https://hackernoon.com/beginner-... | `random` | Colab |
| [`SpeechBrain_First_Encounters.ipynb`](./SpeechBrain_First_Encounters.ipynb) | Harvard Sentences are (http://www.cs.columbia.edu/~hgs/audio/harvard.html) standardized phrases widely used since World War II to test sp... | `speechbrain` | Colab |
| [`Speech_to_Text_with_Wav2Vec_2_0.ipynb`](./Speech_to_Text_with_Wav2Vec_2_0.ipynb) | Adapted from: | `IPython`, `librosa`, `torch`, `transformers` | Colab |
| [`TAPAS_for_predictions.ipynb`](./TAPAS_for_predictions.ipynb) | Source: HuggingFace, (2020). TAPAS Usage: inference. https://huggingface.co/transformers/modeldoc/tapas.html#usage-inference . | `pandas`, `transformers` | Colab |
| [`Table_Parsing_model_HFace_Transformers.ipynb`](./Table_Parsing_model_HFace_Transformers.ipynb) | Reference: Versloot, C., (2021, 10 Mar). Easy Table Parsing with TAPAS, Machine Learning and HuggingFace Transformers . https://www.machi... | `pandas`, `transformers` | Colab |
| [`WER_and_BLEU_Speech_Recognition_Evaluation.ipynb`](./WER_and_BLEU_Speech_Recognition_Evaluation.ipynb) | WER = (S + D + I) / N. | `jiwer`, `sacrebleu` | Colab |
| [`Word2vec_vs_Fasttext.ipynb`](./Word2vec_vs_Fasttext.ipynb) | Source:(Butt, 2020). Word2vec vs Fasttext – A First Look.[Software code]. The Science of Data. https://scienceofdata.org/2020/05/24/word2... | `collections`, `datetime`, `fasttext`, `gensim`, `nltk`, `numpy` | Colab |
| [`fastText_(getting_started).ipynb`](./fastText_(getting_started).ipynb) | Adapted from: Facebook (2020). Python Module. https://fasttext.cc/docs/en/python-module.html | `fasttext`, `tarfile` | Colab |
| [`reportermate.ipynb`](./reportermate.ipynb) | Using this function will take your data and then analyse and render it according to the template provided | `reportermate` | Colab |
| [`table_question_answering_cricket.ipynb`](./table_question_answering_cricket.ipynb) | Adapted from: Bhatt, B., (2021, 1 Apr). Question Answering on Tabular Data with HuggingFace Transformers Pipeline & TAPAS. [Software]. ht... | `pandas`, `transformers` | Colab |
| [`table_question_answering_superbowl.ipynb`](./table_question_answering_superbowl.ipynb) | Adapted from: Bhatt, B., (2021, 1 Apr). Question Answering on Tabular Data with HuggingFace Transformers Pipeline & TAPAS. [Software]. ht... | `pandas`, `transformers` | Colab |
| [`understanding-word-vectors.ipynb`](./understanding-word-vectors.ipynb) | Understanding word vectors | `json`, `math`, `numpy`, `random`, `spacy` | local/script |