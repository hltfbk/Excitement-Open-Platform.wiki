The visualization tool visualizes the annotations of a given text and hypothesis and alignments between them, in an html format.

The tool is defined at the [eu.excitementproject.eop.alignmentedas.p1eda.visualization](https://github.com/hltfbk/Excitement-Open-Platform/tree/master/alignmentedas/src/main/java/eu/excitementproject/eop/alignmentedas/p1eda/visualization) package, of the alignmentedas project. The package contains the Visualizer interface and its implementation.

The [Visualizer](https://github.com/hltfbk/Excitement-Open-Platform/blob/master/alignmentedas/src/main/java/eu/excitementproject/eop/alignmentedas/p1eda/visualization/Visualizer.java) interface provide two options for generating stand-alone html string, with filtering options:
- For a given JCas: the html will contain annotations and alignments.
- For a given TEDecisionWithAlignment: the html will contain annotations, alignments, entailment decision, and feature vector.

```
public interface Visualizer {
	
	/**
	 * Generates an html string, which visualizes the various annotations and alignments defined in the JCas (with filtering options).
	 * 
	 * @param jcas JCas object, composed of text, hypothesis and their annotations (e.g., part-of-speech, dependency relations, alignments)
	 * @return an html string, which visualizes the various annotations and alignments defined in the JCas.
	 * @throws VisualizerGenerationException
	 */
	String generateHTML(JCas jcas) throws VisualizerGenerationException;
	
	/**
	 * Generates an html string, which visualizes the various annotations and alignments defined in the JCas (with filtering options), and some details on the entailment decision
	 * 
	 * @param decision TEDecisionWithAlignment object, composed of JCas, feature vector and entailment decision
	 * @return an html string, which visualizes the various annotations and alignments defined in the JCas, the features, and the entailment decision.
	 * @throws VisualizerGenerationException
	 */
	String generateHTML(TEDecisionWithAlignment decision) throws VisualizerGenerationException;
}
```

