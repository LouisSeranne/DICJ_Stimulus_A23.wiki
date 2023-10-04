# Introduction a blazor:
Permet de découvrir, comprendre les bases de Blazor.
Voici le lien: [LINK](https://learn.microsoft.com/fr-fr/training/paths/build-web-apps-with-blazor/)

# Tuto Microsoft/Crée sa premiere app blazor:
Après la théorie, la pratique! Crée ton premier projet avec la technologie Blazor.
Voici le lien: [LINK](https://dotnet.microsoft.com/en-us/learn/aspnet/blazor-tutorial)
 
# Tuto API dans Blazor:
Voici la troisième étape pour assimiler le projet Stimulus, cette étape est incontournable ! 
Voici le lien: [LINK](https://learn.microsoft.com/en-us/aspnet/core/blazor/call-web-api?view=aspnetcore-7.0&pivots=server)

# Tuto création boutique Blazor(5heures):
Pour être vraiment à l'aise avec Blazor, voici un exercice qui va te permettre de réellement comprendre Blazor, le projet Stimulus est similaire dans de nombreux points. Les créateurs du projet Stimulus, ils se sont servi de cette vidéo pour créer le projet.
Voici le lien: [LINK](https://youtu.be/sHuuo9L3e5c?si=D2DvYzricUIdZBge)

# Tuto Monaco Editor:
Monaco Editor sert a quoi dans le projet? Il permet de mettre de la couleur dans les exercices Python

Voici comment Louis à mis en place Monaco dans le projet:

installé le NuGet

ajouté les 3 lignes de scripts suivantes dans StimulusFrontEnd/Pages/_Hosts.cshtml :

`<script src="_content/BlazorMonaco/jsInterttps://youtu.be/sHuuo9L3e5c?si=D2DvYzricUIdZBge)

# Tuto Monaco Editor:
Monaco Editor sert a quoi dans le projet? Il permet de mettre de la couleur dans les exercices Python

Voici comment Louis à mis en place Monaco dans le projet:

installé le NuGet

ajouté les 3 lignes de scripts suivantes dans StimulusFrontEnd/Pages/_Hosts.cshtml :

* `<script src="_content/BlazorMonaco/jsInterop.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`op.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`

ajouté les 3 usings suivants dans `StimulusFrontEnd/Components/TheorieComponents/Exercice` :

* `@using BlazorMonaco`
* `@using BlazorMonaco.Editor`
* `@using BlazorMonaco.Languages`

ensuite ajouté la balise suivante :

`<StandaloneCodeEditor Id="monaco" ConstructionOptions="EditorConstructionOptions" @ref="_editor" />`

Puis dans la section code, ajouté un `StandaloneEditorConstructionOptions EditorConstructionOptions` afin de paramétrer légèrement l'éditeur

Voici le dépôt Git que j'ai utilisé afin d'intégrer Monaco Editor dans le projet :  [LINK](https://github.com/serdarciplak/BlazorMonaco)



