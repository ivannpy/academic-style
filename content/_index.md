+++
title = "Elena Márquez"
description = "Researcher in machine learning for climate science."

[extra]
role = "Postdoctoral researcher"
affiliations = [
  { name = "Climate Data Lab, Universidad del Valle Central", url = "https://example.org/lab" },
]
interests = [
  "Machine learning for weather and climate",
  "Uncertainty quantification",
  "Physics-informed neural networks",
  "Open scientific software",
]
education = [
  { degree = "PhD in Computer Science", institution = "Universidad del Valle Central", year = "2024" },
  { degree = "MSc in Applied Mathematics", institution = "Instituto Politécnico del Norte", year = "2019" },
  { degree = "BSc in Physics", institution = "Universidad de la Costa", year = "2017" },
]
address = "Office 3.14, Building C  \nUniversidad del Valle Central  \nAv. de las Ciencias 100"

news = [
  { date = 2026-11-30, text = "Gave an invited talk on probabilistic downscaling at the **Regional Climate Workshop**." },
  { date = 2026-09-24, text = "Our paper on [calibrated rainfall forecasts](/publications/calibrated-rainfall/) was accepted at NeurIPS 2026." },
  { date = 2026-06-02, text = "Released version 1.0 of *tidewater*, our library for ocean data pipelines." },
  { date = 2026-02-15, text = "Started a two-year postdoctoral fellowship at the Climate Data Lab." },
]

# The home page is built from these blocks, in this order.
# Types: profile, news, section, text, contact.

[[extra.blocks]]
type = "profile"

[[extra.blocks]]
type = "news"
limit = 4

[[extra.blocks]]
type = "section"
path = "publications"
title = "Selected publications"
featured = true

[[extra.blocks]]
type = "section"
path = "talks"
limit = 3

[[extra.blocks]]
type = "section"
path = "projects"
limit = 3

[[extra.blocks]]
type = "text"
title = "Prospective students"
body = "I co-supervise master's theses on machine learning for environmental data. If you are interested, send me a short email with your CV and the kind of problem you would like to work on."

[[extra.blocks]]
type = "contact"
+++

I study how machine learning can make weather and climate predictions more **reliable**, not only more accurate. My work combines probabilistic deep learning with physical constraints, so that models report honest uncertainty and respect the conservation laws of the systems they describe.

Before my postdoc I completed a PhD on statistical downscaling of precipitation. I also maintain open-source tools for working with large environmental datasets.
