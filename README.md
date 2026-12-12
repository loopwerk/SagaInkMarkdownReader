# SagaInkMarkdownReader

A Markdown reader for [Saga](https://github.com/loopwerk/Saga), which uses [Ink](https://github.com/JohnSundell/Ink) and [Splash](https://github.com/JohnSundell/Splash).

> [!IMPORTANT]
> Please note that Splash does not work using Swift 6 when running on Linux. Considering that its last commit was in 2024, it seems very unlikely that Splash is still fit for production projects. The same goes for Ink, which has gone even longer without a commit. Please consider [SagaParsleyMarkdownReader](https://github.com/loopwerk/SagaParsleyMarkdownReader) instead.

## Usage

Include `SagaInkMarkdownReader` in your Package.swift as usual:

```swift
let package = Package(
  name: "MyWebsite",
  dependencies: [
    .package(name: "Saga", url: "https://github.com/loopwerk/Saga.git", from: "0.11.0"),
    .package(name: "SagaInkMarkdownReader", url: "https://github.com/loopwerk/SagaInkMarkdownReader", from: "0.3.0"),
  ],
  targets: [
    .target(
      name: "MyWebsite",
      dependencies: ["Saga", "SagaInkMarkdownReader"]),
  ]
)
```

And then in your website you can `import SagaInkMarkdownReader` and use `inkMarkdownReader` as you would do the default `markdownReader`.
