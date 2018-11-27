- Mise en place d'une licence 
- Créer un Readme : Comment fonctionne l'app / Comment l'installer / Modules internes / Comment contribuer 
- Wireframes à placer dans le wiki 
- Réorganiser les composants dans des dossiers
- Composant de base à renommer 
- Sortir le <BrowserRouter> et le placer dans l'index 
- À la création d'un composant, toujours associer un fichier CSS et une classe qui lui est propre 
- Pour chaque page, créer un composant, éviter l'utilisation du `render` dans les routes, sauf dans le cas ou vous souhaitez passer d'autres props 
- Ajouter les villes dans l'URL (paramètre ou query) ou en localStorage 
- 404 _via_ `<Route  component={Page404}/>` à la fin des routes 
- Pour les appels d'API priviligier la création d'adapters 
- Transformer les classes avec seulement un render en stateless 
- Mise en place d'un Eslint dans le package.json : 
	```
	"eslintConfig": {
    "extends": "airbnb",
    "parser": "babel-eslint",
    "rules": {
      "react/jsx-filename-extension": [
        "js",
        "jsx"
      ]
    }
  },
  ```
    et faire `npm i eslint-config-airbnb`  


 ```
 import React from 'react';
import IconButton from '@material-ui/core/IconButton';
import ArrowBackIos from '@material-ui/icons/ArrowBackIos';
import PropTypes from 'prop-types';

const ButtonBack = ({ method }) => (
  <div className="ButtonBack">
    <IconButton onClick={method}>
      <ArrowBackIos />
    </IconButton>
  </div>
);

ButtonBack.propTypes = { method: PropTypes.object };

ButtonBack.defaultProps = { method: 'toto' };

export default ButtonBack;
```
- Possibilité de typer les paramètres et les retours : 
```
function myAge(age:number):boolean {
  console.log(age);
  return true;
}
```
- Passer sur du SCSS, après avoir installé `node-sass` 