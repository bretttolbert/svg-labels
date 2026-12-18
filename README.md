# svg-labels

A public collection of printable SVG labels for tools and supplies around my workshop and home.

The collection grew out of a simple organization problem: I kept buying duplicate tools and supplies because I could not find what I already owned. GitHub Copilot in VS Code helped turn that problem into a source-controlled graphics workflow for making labels that are easy to spot and easy to revise.

Read the [background and workflow in my blog post](https://bretttolbert.github.io/dev/2026/12/03/svg-labels-with-copilot.html).

![Metric and imperial toolbox label](./MetricImperial/MetricImperial.svg)

## Why SVG

SVG is well suited to printable labels:

- Text and shapes remain sharp at any size because the artwork is vector-based.
- The XML source is human-readable and can be edited directly in a text editor or by an AI coding assistant.
- Individual shapes, text, colors, alignment, and labels can be revised without degrading the rest of the image.
- The source can be resized for different storage containers or shelving layouts.

This is more convenient than hand-drawing every line and produces more predictable results than starting with AI-generated raster artwork. Copilot can also trace an existing black-and-white raster graphic into editable SVG paths when needed.

## The label collection

| Label set | SVG | Example |
| --- | --- | --- |
| [Metric and imperial toolboxes](./MetricImperial/) | [MetricImperial.svg](./MetricImperial/MetricImperial.svg) | [![Example](./MetricImperial/examples/example-usage.jpg)](./MetricImperial/examples/example-usage.jpg) |
| [Socket wrenches and accessories](./SocketWrenches/) | [SocketWrenches.svg](./SocketWrenches/SocketWrenches.svg) | [![Example](./SocketWrenches/examples/example-usage.jpg)](./SocketWrenches/examples/example-usage.jpg) |
| [Replacement O-rings](./O-Rings/) | [o-rings.svg](./O-Rings/o-rings.svg) | [![Example](./O-Rings/examples/example-usage.jpg)](./O-Rings/examples/example-usage.jpg) |
| [USB cables](./USBCables/) | [USBCables.svg](./USBCables/USBCables.svg) | [![Example](./USBCables/examples/example-usage.jpg)](./USBCables/examples/example-usage.jpg) |
| [Sewing kit](./SewingKit/) | [SewingKit.svg](./SewingKit/SewingKit.svg) | [![Example](./SewingKit/examples/example-usage.jpg)](./SewingKit/examples/example-usage.jpg) |

Some directories include `.vscode` settings, source graphics, inspiration images, and variant files alongside the printable SVG.

## AI-assisted workflow

1. Describe the desired label, dimensions, text, icons, and visual hierarchy.
2. Ask Copilot to generate an initial SVG implementation.
3. Open the result in a browser or GIMP and inspect spacing and details.
4. Request focused revisions to individual shapes, colors, labels, or alignment.
5. Repeat until the graphic is readable and printable.

The SVG source is the design, so this feedback loop stays precise and source-controlled. Raster tracing can be useful for a reference icon or existing symbol, preferably from a clean black-and-white image.

## Printing

My preferred setup is:

- A Brother MFC-J1010DW inkjet printer
- [Full-size glossy sticker paper sheets](https://www.amazon.com/dp/B09ZBKC894)
- GIMP to rasterize and print the SVG at 300 pixels per inch
- Cutting or separating the printed labels as needed

For small items such as O-rings, I print the label on glossy paper, place it inside a gallon-size Ziploc bag, and tape magnets inside the bag. The labeled bags can then be attached to the railings of metal garage shelving.

DYMO label makers offer only relatively small, text-oriented labels. Larger graphic labels with icons are much easier to spot in a cluttered garage or workshop.

## License

Original material in this repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE), to the extent the contributors have the rights to do so. Third-party material may be subject to separate rights and terms.
