Welcome to the Orchestrator wiki!

Advanced Examples

# Using pivots (similar to a flatmap)

This should be used when the output of a module returns an array of results and each of those results should be processed separately in subsequent steps of the Orchestrator pipeline.

For example, in a pipeline for processing audio files, first there are some steps that extract emotions from audio. Then, the next step makes a transcription of such audio and will split that into sentences. We finally want to have of those sentences processed separately.

Using "Pivots" a new document will be created for each sentence with that particular sentence in the output field and with a copy of the rest of the fields.

So, taking this module configuration as an example:

`ip = "some.example.ip"`
`port = 1234`
`method = "GET"`
`requestUrl = "extractTranscription?uuid=${uuid}"`
`response.json.map {`
  `arousal = "entries.emotions.arousal"`
  `valence = "entries.emotions.valence"`
  `text = "Text"`
`}`
`response.json.pivotPath = "response"`
`pivotId="${video_id}"`
`pivotName="videoId"`
`outputField = "audioAnalysis"`





