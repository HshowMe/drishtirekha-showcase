# Phrases and languages

[Back to README](../README.md)

## Format

Each phrase has an id and one text per language. Each category has a name in both languages, an icon and a color.

```ts
interface Phrase   { id: string; textEn: string; textBn: string; isFavorite?: boolean; useCount?: number }
interface Category { id: string; nameEn: string; nameBn: string; icon: any; phrases: Phrase[]; color?: string }
```

The defaults hold **6 categories and 34 phrases**. Phrases are kept on the device, and the last-spoken phrase is stored so it can be replayed.

## Default phrases

### Needs
| English | বাংলা |
| --- | --- |
| I need water | আমার জল দরকার |
| I am hungry | আমি ক্ষুধার্ত |
| I need to use the bathroom | আমাকে বাথরুমে যেতে হবে |
| I am cold | আমার ঠান্ডা লাগছে |
| I am hot | আমার গরম লাগছে |
| I need my medicine | আমার ওষুধ দরকার |

### Pain
| English | বাংলা |
| --- | --- |
| I am in pain | আমার ব্যথা হচ্ছে |
| My head hurts | আমার মাথা ব্যথা |
| My back hurts | আমার পিঠ ব্যথা |
| I feel nauseous | আমার বমি বমি লাগছে |
| I cannot breathe well | আমি ভালোভাবে শ্বাস নিতে পারছি না |
| I feel dizzy | আমার মাথা ঘুরছে |

### Emotions
| English | বাংলা |
| --- | --- |
| I am happy | আমি খুশি |
| I am sad | আমি দুঃখিত |
| I am tired | আমি ক্লান্ত |
| I am scared | আমি ভয় পাচ্ছি |
| I love you | আমি তোমাকে ভালোবাসি |
| Thank you | ধন্যবাদ |

### Requests
| English | বাংলা |
| --- | --- |
| Please come here | এখানে আসুন |
| Please turn on the light | আলো জ্বালান |
| Please turn off the light | আলো নিভান |
| Please change my position | আমার অবস্থান পরিবর্তন করুন |
| Please call the doctor | ডাক্তার ডাকুন |
| Please wait | অপেক্ষা করুন |

### Free Speech
| English | বাংলা |
| --- | --- |
| Yes | হ্যাঁ |
| No | না |
| I do not know | আমি জানি না |
| Please repeat | আবার বলুন |
| I understand | আমি বুঝেছি |
| I do not understand | আমি বুঝিনি |

### Emergency
| English | বাংলা |
| --- | --- |
| Help me now! | এখনই সাহায্য করুন! |
| Call ambulance! | অ্যাম্বুলেন্স ডাকুন! |
| I cannot breathe! | আমি শ্বাস নিতে পারছি না! |
| Something is wrong! | কিছু ভুল হচ্ছে! |

## Speech

Phrases are spoken with `expo-speech`:

| Language | Code | Rate | Pitch |
| --- | --- | --- | --- |
| English | `en-US` | 0.85 | 1.0 |
| Bangla | `bn-BD` | 0.85 | 1.0 |

A new selection stops any phrase still being spoken. The last phrase can be replayed with the replay button, and "Speak on select" can be turned off in Settings.

Voices come from the device, so Bangla quality and availability depend on the `bn-BD` voices installed on it.

## The Bangla text

The Bangla phrases are starter translations. Have a native speaker, ideally one who knows the user's own dialect and wording, review them before real use.
