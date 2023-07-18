A list of tools available

***

| Tool | Description | Use API_KEY ? |
|---|---|---|
| [arxiv_search](#arxiv_search) | Search 3 most relevant research papers from arxiv.org | No |
| [calculator](#calculator) | Solve arithmetic calculations and return a number | No |
| [code_interpreter](#code_interpreter) | Execute Python codes | No |
| [write_file](#write_file) | Write strings to a file in the local hardisk | No |
| [read_file](#read_file) | Read strings from a existing file in the local hardisk | No |
| [google_search](#google_search) | Search relevant results from google.com | No |
| [text_to_speech](#text_to_speech) | Convert text into speech | No |
| [text_to_image](#text_to_image) | Generate images based on input prompts | No |
| [text_to_video](#text_to_video) | Generate videos based on input prompts | No |
| [visual_question_answer](#visual_question_answer) | Answer a question based on a given image | No |
| [image_caption](#image_caption) | Generate a caption for a given image | No |
| [speech_to_text](#speech_to_text) | Transcribe a speech audio into texts | No |
| [image_to_text](#image_to_text) | Generate a prompt for StableDiffusion that matches the input image | No |
| [search_doc](#search_doc) | search for the most relevant text chunk in a document | No |
| [shell](#shell) | Execute bash commands and returns the output | No |
| [summarize](#summarize) | Summarize a long text | No |
| [get_today_weather](#get_today_weather) | Get the current weather information for a given location | [Yes](https://www.weatherapi.com/) |
| [get_future_weather](#get_today_weather) | Get the weather information in the upcoming days for a given location | [Yes](https://www.weatherapi.com/) |
| [web_page](#web_page) | Get web content from a given url | No |
| [wikipedia](#wikipedia) | Search relevant results from Wikipedia | No |
| [wolfram_alpha](#wolfram_alpha) | A WolframAlpha engine for solving algebraic equations | [Yes](https://products.wolframalpha.com/api/) |

***

## <span id="arxiv_search">arxiv_search</span>
**Description:** Search engine from arxiv.org. It returns several relevant paper titles, authors, and short summaries. The input should be a search query.

**Location:** [arixv_search.ArxivSearch](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/arxiv_search.py#L6)

**Setup:** *pip install arxiv*


## <span id="calculator">calculator</span>
**Description:** A calculator that can compute arithmetic expressions. Useful when you need to perform math calculations. The input should be a mathematical expression.

**Location:** [calculator.Calculator](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/calculator.py#L29)

## <span id="code_interpreter">code_interpreter</span>
**Description:** Execute Python codes. The input is a string containing Python codes.

**Location:** [code_interpreter.PythonCodeInterpreter](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/code_interpreter.py#L32)

## <span id="write_file">write_file</span>
**Description:** Write strings to a file in hardisk. The inputs are file_path and a text string.

**Location:** [file_operation.WriteFile](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/file_operation.py#L12)

## <span id="read_file">read_file</span>
**Description:** Read a file from hardisk. The input is file_path.

**Location:** [file_operation.ReadFile](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/file_operation.py#L42)

## <span id="google_search">google_search</span>
**Description:** Search results from Google. The input is a search query.

**Location:** [google_search.GoogleSearch](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/google_search.py#L8)

## <span id="text_to_speech">text_to_speech</span>
**Description:** Convert input texts into a speech audio

**Location:** [gradio.TTS](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L8)

## <span id="text_to_image">text_to_image</span>
**Description:** Generate an image based on the input prompt

**Location:** [gradio.TextToImage](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L47)

## <span id="text_to_video">text_to_video</span>
**Description:** Generate a video based on the input prompt

**Location:** [gradio.TextToVideo](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L60)

## <span id="visual_question_answer">visual_question_answer</span>
**Description:** Answer a question based on a given image

**Location:** [gradio.VisualQA](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L21)

## <span id="image_caption">image_caption</span>
**Description:** Generate a caption for a given image

**Location:** [gradio.ImageCaption](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L34)

## <span id="speech_to_text">speech_to_text</span>
**Description:** Transcribing speech audio into a text transcript.

**Location:** [gradio.AudioToText](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L73C7-L73C18)

## <span id="image_to_text">image_to_text</span>
**Description:** Generate a prompt for StableDiffusion that matches the input image

**Location:** [gradio.ImageToPrompt](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/gradio.py#L86)

## <span id="search_doc">search_doc</span>
**Description:** Search for the most relevant text chunk in a document

**Location:** [search_doc.SearchDoc](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/search_doc.py#L12)

## <span id="shell">shell</span>
**Description:** Execute bash commands and returns the output.

**Location:** [bash.RunShell](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/shell.py#L136)

## <span id="summarize">summarize</span>
**Description:** Summarize a long text into a short one

**Location:** [Not available]()

## <span id="get_today_weather">get_today_weather</span>
**Description:** Get the current weather information for a given location

**Location:** [weather.GetTodayWeather](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/weather.py#L14)

## <span id="get_future_weather">get_future_weather</span>
**Description:** Get the weather information in the upcoming days for a given location

**Location:** [weather.GetFutureWeather](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/weather.py#L54)

## <span id="web_page">web_page</span>
**Description:** Get web content from a given url

**Location:** [web_page.WebPage](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/web_page.py#L9)

## <span id="wikipedia">wikipedia</span>
**Description:** Search relevant results from Wikipedia

**Location:** [wikipedia.Wikipedia](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/wikipedia.py#L40)

## <span id="wolfram_alpha">wolfram_alpha</span>
**Description:** A WolframAlpha engine for solving algebraic equations

**Location:** [wolfram_alpha.WolframAlpha](https://github.com/Gentopia-AI/Gentopia/blob/4589daa16036d1fc72e24f50ccd1970f250be575/gentopia/tools/wolfram_alpha.py#L28)


