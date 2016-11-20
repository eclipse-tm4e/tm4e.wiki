# Eclipse

## Extension Point

### grammars

Support XML TextMate language grammar (plist) and JSON TextMate language grammar (VSCode like).
 
```xml
<extension
      point="org.eclipse.language.textmate.eclipse.grammars">
   <grammar
   		scopeName="source.json"
        path="./syntaxes/JSON.tmLanguage" >
   </grammar>      
   <scopeNameContentTypeBinding
         contentTypeId="org.eclipse.languageserver.languages.json"
         scopeName="source.json">
   </scopeNameContentTypeBinding>
</extension>
```

### themes

Support for CSS Theme (TODO support for TextMate theme).

```xml
<extension
      point="org.eclipse.language.textmate.eclipse.themes">
   <theme
         id="org.eclipse.language.textmate.eclipse.themes.Light"
   		name="Light"
         path="./themes/Light.css" >
   </theme>
      
   <!-- Use SolarizedLight theme for CSS -->
   <themeContentTypeBinding
         contentTypeId="org.eclipse.languageserver.languages.css"
         themeId="org.eclipse.language.textmate.eclipse.themes.SolarizedLight">
   </themeContentTypeBinding>
            
</extension>
```

## TMPresentationReconclier

Provide the TMPresentationReconclier

## With TextEditor

```java
package org.eclipse.language.textmate.eclipse.samples.typescript;

import org.eclipse.jface.text.presentation.IPresentationReconciler;
import org.eclipse.jface.text.source.ISourceViewer;
import org.eclipse.jface.text.source.SourceViewerConfiguration;
import org.eclipse.language.textmate.core.grammar.IGrammar;
import org.eclipse.language.textmate.core.registry.Registry;
import org.eclipse.language.textmate.eclipse.text.TMPresentationReconciler;
import org.eclipse.language.textmate.eclipse.themes.ITokenProvider;
import org.eclipse.language.textmate.eclipse.themes.css.CSSTokenProvider;

public class TypeScriptViewerConfiguration extends SourceViewerConfiguration {

	@Override
	public IPresentationReconciler getPresentationReconciler(ISourceViewer viewer) {
		// Defines a TextMate Presentation reconcilier
		TMPresentationReconciler reconciler = new TMPresentationReconciler();
		// Set the TypeScript grammar
		reconciler.setGrammar(getGrammar());
		// Set the token provider used to style editor tokens
		reconciler.setTokenProvider(getTokenProvider());
		return reconciler;
	}

	private IGrammar getGrammar() {
		// TODO: cache the grammar
		Registry registry = new Registry();
		try {
			return registry.loadGrammarFromPathSync("TypeScript.tmLanguage",
					TypeScriptViewerConfiguration.class.getResourceAsStream("TypeScript.tmLanguage"));
		} catch (Exception e) {
			e.printStackTrace();
			return null;
		}
	}

	private ITokenProvider getTokenProvider() {
		// TODO: cache the token provider
		return new CSSTokenProvider(TypeScriptViewerConfiguration.class.getResourceAsStream("style.css"));
	}
}
```

```java
package org.eclipse.language.textmate.eclipse.samples.typescript;

import org.eclipse.ui.editors.text.TextEditor;

public class TypeScriptEditor extends TextEditor {

	public TypeScriptEditor() {
		setSourceViewerConfiguration(new TypeScriptViewerConfiguration());
	}
}
```

## With GenericEditor

```xml
<extension
      point="org.eclipse.ui.genericeditor.presentationReconcilers">
   <presentationReconciler
         class="org.eclipse.language.textmate.eclipse.text.TMPresentationReconciler"
         contentType="org.eclipse.languageserver.languages.csharp">
   </presentationReconciler>
</extension>
```