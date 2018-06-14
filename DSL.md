# Planning
- Flow: 
  - Data -> Representation -> Feature -> Retrieval 
  - Music -> [Expression, [Notes]] -> Fractal dimension -> Examine

- Operations:
  - Parse: Midi -> Grouping structures 
  - Zooming in and out 
    - Preconfigured: metrical (zooming in and out on strong and weak beats)
    - Regular: adjust zoom in and out with regular windows
      - Window size
      - Overlap
    - Domain knowledge: ad-hoc (try your own music theory) 
  - Pattern candidates 
    - based on fractal dimensions

# Original Examples
## Types
type PatternCandidates = [Occurrences]

type Occurrences = (BeginningTime, Duration)

type FractalPatternDict = Dict(FractalDimension,PatternCandidates)

## Functions
Parse :: Midi -> [TimeSignature, [(pitch, ticks)]]

Zoom :: Midi -> Config -> MusicTree
(Encode different levels of granularity in a tree)
(Laziness can be used here)

CalcMass :: Tree -> Int

CalcFractalDimension :: MusicTree -> CalcMass -> Float

GetPatternCandidates :: Midi -> [PatternCandidates]

# Extensions
## Extension on TimeSignature -> Expression
Essentially putting weights (hidden variables) on the notes. 

type ExpressionMetricBasic = Strong | Weak 

type ExpressionMetric = Strong | Substrong | Weak

type ExpressionPerformance = Stress | Soft | None

type ExpressionDynamics = fff | ff | f | None | p | pp | ppp

`Parse :: Midi -> [[Expression], [Notes]]`
