# 🎤 BetterScriber

A powerful multi-language voice-to-text transcription tool that automatically detects languages and translates audio content to English. Built with OpenAI's Whisper API and GPT-4 for high-accuracy transcription and translation.

## ✨ Features

- 🌍 **Multi-language Support** - Automatically detects and transcribes audio in any language
- 🇺🇸 **English Translation** - Translates all detected languages to English  
- 🎵 **Multiple Audio Formats** - Supports both MP3 and OPUS audio files
- 🔄 **Automatic Conversion** - Seamlessly converts OPUS files to MP3 before processing
- 📊 **Detailed Analysis** - Provides language detection, timestamps, and segment analysis
- 💾 **JSON Export** - Saves all transcription results in structured format
- 🔒 **Secure** - Uses environment variables for API key management

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- FFmpeg (for audio conversion)
- OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ilavanyajain/betterscriber.git
   cd betterscriber
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Install FFmpeg**
   ```bash
   # macOS
   brew install ffmpeg
   
   # Ubuntu/Debian
   sudo apt install ffmpeg
   
   # Windows: Download from ffmpeg.org
   ```

4. **Set up API key**
   Create a `.env` file:
   ```bash
   OPENAI_API_KEY=your_openai_api_key_here
   ```

## 🎯 Usage

1. **Place your audio file** in the project directory
2. **Update the filename** in `main.py` (line ~200):
   ```python
   audio_file = "your-audio-file.opus"  # or .mp3
   ```
3. **Run the script**:
   ```bash
   python3 main.py
   ```

### Supported Formats

- **Input**: `.opus`, `.mp3`
- **Output**: Automatically converts OPUS to MP3, then processes for transcription

## 📁 Project Structure

```
betterscriber/
├── main.py                          # Main transcription script
├── opus_to_mp3_converter.py        # OPUS to MP3 converter utility
├── requirements.txt                 # Python dependencies
├── .env                            # Environment variables (create this)
└── README.md                       # This file
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file:
```bash
OPENAI_API_KEY=your_openai_api_key_here
```

### API Settings

- **Whisper Model**: `whisper-1` for transcription
- **GPT Model**: `gpt-4o-mini` for translation
- **Temperature**: 0.0 for transcription, 0.1 for translation

## 📊 Output

### transcription_results.json

```json
{
  "detected_languages": ["hindi"],
  "language_segments": {
    "hindi": [
      {
        "start": 0.0,
        "end": 3.5,
        "text": "नमस्ते, कैसे हो आप?"
      }
    ]
  },
  "english_translations": {
    "hindi": "Hello, how are you?"
  },
  "full_transcript": "नमस्ते, कैसे हो आप?"
}
```

## 🛠️ Utilities

### OPUS to MP3 Converter

```bash
# Single file
python3 opus_to_mp3_converter.py input.opus

# Batch conversion
python3 opus_to_mp3_converter.py input_directory --batch

# Quality options
python3 opus_to_mp3_converter.py input.opus -q high    # Best
python3 opus_to_mp3_converter.py input.opus -q medium  # Good
python3 opus_to_mp3_converter.py input.opus -q low     # Standard
```

## 🔍 Troubleshooting

| Issue | Solution |
|-------|----------|
| FFmpeg not found | Install FFmpeg: `brew install ffmpeg` |
| API key not found | Check `.env` file exists with `OPENAI_API_KEY` |
| Audio file not found | Verify filename in `main.py` matches your file |
| Conversion failed | Ensure FFmpeg is properly installed |

## 📈 Performance Tips

- Higher quality audio = better transcription accuracy
- Larger files take longer to process
- Some languages may require more processing time
- Be mindful of OpenAI API rate limits and costs

## 🔐 Security

- **Never commit your `.env` file** to version control
- **Keep your API key private** and secure
- **Use environment variables** for all sensitive configuration

## 📝 License

This project is for educational and personal use. Please respect OpenAI's terms of service and API usage policies.

## 🤝 Contributing

Feel free to:
- Report bugs and issues
- Suggest new features
- Improve documentation
- Optimize performance

---

**Happy Transcribing! 🎵✨**
