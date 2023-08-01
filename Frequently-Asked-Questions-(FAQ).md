# Language Support Questions

## How many languages does LMRank support?

LMRank currently supports 14 languages in total, as listed in the table below:

| Language | Code |
|----------|------|
| English 🇬🇧|  en  |
| Greek 🇬🇷|  el  |
| Danish 🇩🇰|  da  |
| Catalan <img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Flag_of_Catalonia.svg" width="15" height="10"> |  ca  |
| Dutch 🇳🇱|  nl  |
| Finnish 🇫🇮|  fi  |
| French 🇫🇷|  fr  |
| German 🇩🇪|  de  |
| Italian 🇮🇹|  it  |
| Japanese 🇯🇵|  ja  |
| Norwegian 🇳🇴<br>(Borkmal) |  nb  |
| Portuguese 🇵🇹| pt  |
| Spanish 🇪🇸|  es  |
| Swedish 🇸🇪|  sv  |

## Will other languages be supported in the future?

LMRank uses the technique of dependency parsing to form candidate keyphrases, which utilizes spaCy's noun chunks.  
When spaCy adds a small model (sm) with noun-chunk support for a language, support for it can be easily added.

# Practical questions

## Are there any examples that show me how to use LMRank?

You can see some examples at [Google Colab](https://colab.research.google.com/drive/1rzjfnkKQ7EDdEFaLDhJspw7WdcKh9ipV?usp=sharing) or [GitHub](https://github.com/NC0DER/LMRank/blob/main/examples/LMRank.ipynb)

## Can I use a different transformer model from HuggingFace?

Yes, see the relevant question in the examples linked above.

# Research Questions

## Where can I find the datasets used in the experiments of the publication?

The datasets are available in this [link](https://drive.google.com/drive/folders/1ziElrM1Y3Wp1vLK21OPtsN7Da-bbR7Sb)

## How can I extract the keyphrases for a specific dataset using LMRank?
Setup the `base_path` in main.py for the dataset directory and run `main()`.  

## How can I benchmark the LMRank approach?

Setup the `output_path` in main.py for the `lmrank_timings.csv` and run `benchmark()`.