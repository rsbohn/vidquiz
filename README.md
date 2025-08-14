# VidQuiz

VidQuiz is a tool for automatically generating quizzes from the transcripts of online videos. Given a video URL, VidQuiz downloads the transcript, analyzes its content, and produces a quiz to help reinforce learning or test comprehension. While optimized for video transcripts, VidQuiz can potentially work with any text content.

## Features

- **Transcript Download**: Fetches transcripts from supported online video platforms.
- **Quiz Generation**: Creates multiple-choice questions based on transcript content.
- **Flexible Input**: Can be adapted to generate quizzes from other text sources (articles, lectures, etc.).
- **Customizable Output**: Quiz format and difficulty can be tailored.

## Use Cases

- Study aid for recorded lectures and educational videos
- Self-assessment for online courses
- Content review for meetings, podcasts, or webinars
- Adapting reading material into quizzes

## Installation

```bash
git clone https://github.com/rsbohn/vidquiz.git
cd vidquiz
# Add installation instructions for dependencies here
```

## Usage

```bash
python vidquiz.py --url <video_url>
```

- Replace `<video_url>` with the link to the online video.
- Additional options may be available (see below).

## Example

```bash
python vidquiz.py --url "https://www.youtube.com/watch?v=example"
```

The script will output a quiz based on the video's transcript.

## Options

- `--url`: URL of the online video
- `--output`: Path for the generated quiz file (optional)
- `--format`: Output format (e.g., text, JSON, etc.)
- `--source`: Optionally specify a text file instead of a video URL

## Requirements

- Python 3.x
- Additional dependencies may be required for transcript fetching (see [requirements.txt](requirements.txt))

## Extending

VidQuiz is built to be extensible. You can add support for more video platforms, quiz formats, or text sources.

## License

MIT License

## Contributing

Contributions are welcome! Please submit issues or pull requests via GitHub.

## Acknowledgments

Inspired by the need for better tools for video-based learning and self-assessment.
