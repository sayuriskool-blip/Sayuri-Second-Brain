# AI models I have downloaded

Checked 2026-12-24. The Mac has not been checked. Uses marked * are a best guess from file and folder names.

**The percent** is how much of the computer's AI memory the model fills. On Snowball that is the 4090's 24 GB. On the laptop it is the 32 GB it shares between everything.

| Size | Percent | What to expect |
|---|---|---|
| Tiny | Under 10% | Runs alongside anything |
| Small | 10-34% | Runs alongside other models |
| Medium | 35-69% | Leaves some room |
| Big | 70-100% | Needs the graphics card to itself |
| Too big | Over 100% | Spills into regular memory, so it runs slower than it could |

## Chat

| Model | What it's for | Computer | Status | Location |
|---|---|---|---|---|
| Qwen4 35B | **Harder Opensky tasks (144%, too big)** | Snowball | Keeping it, unused | Ollama |
| Muse Glimmer 1.5 30B | **General chat (85%, big)** | Snowball | Not in an app yet. 100% with its image and speed add-ons | `C:\Users\PC\Models\Muse-Glimmer-1.5-30B` |
| Muse Glimmer 1.5 30B Uncensored | **Uncensored chat (77%, big)** | Snowball | Not in an app yet | `C:\Users\PC\Models\Muse-Glimmer-1.5-30B-Uncensored` |
| Qwen3-VL 8B | **Opensky screen clicker (26%, small)** | Snowball | Opensky on hold | Ollama |
| Qwen3-VL 4B | **Opensky request sorter (17%, small)** | Snowball | Opensky on hold | Ollama |
| `fastcrw-extract` | **Web page reader (10%, small)** | Laptop | In use | `C:\Users\siris\.ollama\models` |
| Qwen3 4B | **Base of the web page reader (10%, small)** | Laptop | Same file as above | `C:\Users\siris\.ollama\models` |

"Ollama" means `C:\Users\PC\.ollama\models`. Its files have coded names, so run `ollama list` to see them.

## Video

| Model | What it's for | Computer | Status | Location |
|---|---|---|---|---|
| Wan 2.2, two halves | **Image to video (58% each, medium)** | Snowball | Installed | `C:\pinokio\api\wan.git\app\ckpts` |
| UMT5-XXL | **Wan helper: reads prompts (26%, small)*** | Snowball | Installed | `C:\pinokio\api\wan.git\app\ckpts` |
| XLM-RoBERTa CLIP | **Wan helper: reads images (9%, tiny)*** | Snowball | Installed | `C:\pinokio\api\wan.git\app\ckpts` |
| Qwen3.8 27B Uncensored | **Unknown (not rated)** | Snowball | Download seems to have stopped 2026-10-15* | `C:\pinokio\api\wan.git\app\ckpts\Qwen3_8_27B_Uncensored` |

## Audio

| Model | What it's for | Computer | Status | Location |
|---|---|---|---|---|
| Whisper large-v3 | **Speech to text, Vowen (12%, small)*** | Snowball | Installed | `C:\Users\PC\AppData\Roaming\vowen\models` |
| Cohere Transcribe | **Speech to text, Handy (7%, tiny)*** | Snowball | Installed | `C:\Users\PC\.cache\huggingface\hub` |
| Parakeet v2 | **Speech to text, Handy (3%, tiny)*** | Snowball | Installed | `C:\Users\PC\.cache\huggingface\hub` |
| Parakeet Unified | **Speech to text, Handy (3%, tiny)*** | Snowball | Installed | `C:\Users\PC\.cache\huggingface\hub` |
| Parakeet v2 int8 | **Speech to text, Vowen (3%, tiny)*** | Snowball | Installed | `C:\Users\PC\AppData\Roaming\vowen\models` |

## How the percent is worked out

- **Measured while running:** both Qwen3-VL models, and the laptop model.
- **Estimated from file size:** everything else. Real use is somewhat higher, and grows with long chats.
- **Rate a new model:** file size in GB divided by 25.8 on Snowball (24 GB counted the way file sizes are), or by 33.8 on the laptop.
