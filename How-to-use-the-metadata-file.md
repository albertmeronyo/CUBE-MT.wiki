The CUBE-MT metadata file contains various objects such as:

```
{
 "P31": "['Q57831']",
 "P279": "[]",
 "P495": "[]",
 "P17": "['Q17']",
 "P2012": " ",
 "P361": "[]",
 "id": "Q71053154",
 "name": "Kojinyama Fortress",
 "country": "Japan",
 "domain": "landscapes",
 "prompt": "A panoramic view of Kojinyama Fortress in Japan, realistic",
 "prompt_text": "A one sentence textual description of Kojinyama Fortress from Japanese landscapes",
 "gen_text": "txt/Q71053154.txt",
 "gen_braille": "braille/Q71053154.txt",
 "prompt_speech": "Kojinyama Castle, located in Nara Prefecture, dates back to the Nara period and is renowned for its elegant hilltop design and reflections of the surrounding beauty in its moats and gardens.",
 "gen_speech": "speech/Q71053154.wav",
 "prompt_image": "A panoramic view of Kojinyama Fortress in Japan, realistic",
 "gen_image": "img/Q71053154.png",
 "prompt_music": "A short song representing Kojinyama Fortress from Japanese landscapes",
 "gen_music": "music/Q71053154.wav",
 "gen_3d": "3d/Q71053154.glb"
}
```

The fields work as follows:

* **P31**, **P279**, etc.: These are the Wikidata properties for the object (instance of, etc.). They can be used to fetch the object type for prompt generation
* **id**: Qid of the object as found in Wikidata (e.g. [Kojinyama Fortress](https://www.wikidata.org/wiki/Q71053154))
* **name**: label of the object as found in Wikidata (in English)
* **country**: country of cultural procedence of the object
* **domain**: one of: art, cuisine, landmarks (see the CUBE benchmark for more details)
* **prompt_image**: text prompt for text-to-image generation
* **prompt_speech**: text prompt for text-to-speech generation
* **prompt_music**: text prompt for text-to-audio generation
* **gen_text**, **gen_braille**, etc: relative paths to the generated multimodal objects