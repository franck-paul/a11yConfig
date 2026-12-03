# a11yConfig

[![Release](https://img.shields.io/github/v/release/franck-paul/a11yConfig)](https://github.com/franck-paul/a11yConfig/releases)
[![Date](https://img.shields.io/github/release-date/franck-paul/a11yConfig)](https://github.com/franck-paul/a11yConfig/releases)
[![Issues](https://img.shields.io/github/issues/franck-paul/a11yConfig)](https://github.com/franck-paul/a11yConfig/issues)
[![License](https://img.shields.io/github/license/franck-paul/a11yConfig)](https://github.com/franck-paul/a11yConfig/blob/main/LICENSE)

## Présentation

Ajoute au blog et/ou à l’administration de Dotclear les réglages d’accessibilité proposés par Access42 AccessConfig, afin d’améliorer la lisibilité des pages.

Extension Dotclear qui intègre l’outil Access42 AccessConfig : https://accessconfig.a11y.fr/.

Cet outil propose des réglages qui améliorent la lisibilité des pages. Il peut être activé pour le blog **et/ou** pour l’administration de Dotclear (préférences utilisateur).

Les réglages proposés actuellement sont :

1. Renforcement ou inversion du contraste
1. Remplacement de la police (dyslexie)
1. Interligne
1. Justification du texte du texte
1. Remplacement des images

Les réglages sont accessibles dans une boîte de dialogue ouverte par un bouton. Le plugin fournit un widget qui contient ce bouton ou l’insère automatiquement dans l’en-tête ou le pied de page du blog. Dans l’administration, un bouton peut également être inséré dans l’en-tête ou le pied de page.

Le bouton peut prendre la forme d’une icône de fauteuil roulant ou de déficience visuelle.

## Moteur de templates Dotclear

Le widget peut être inséré directement dans un fichier de template du thème avec le code suivant :

```xml
<tpl:Widget id="a11yConfig">
    <setting name="buttonname">Paramètres d’accessibilité</setting>
    <setting name="icon">0</setting> (1 = fauteuil roulant, 2 = déficience visuelle)
    <setting name="font">1</setting> (0 = désactiver cette option)
    <setting name="linespacing">1</setting> (0 = désactiver cette option)
    <setting name="justification">1</setting> (0 = désactiver cette option)
    <setting name="contrast">1</setting> (0 = désactiver cette option)
    <setting name="image">1</setting> (0 = désactiver cette option)
    <setting name="offline">0</setting> (1 = masquer ce widget)
</tpl:Widget>
```

Remarque : tous les réglages sont facultatifs. Les valeurs par défaut (en anglais) sont indiquées ci-dessus.

Une balise de template peut également être insérée avec le code suivant :

```xml
{{tpl:AccessConfig [option [option […]]]}}
```

Les options disponibles sont :

* title="Paramètres d’accessibilité"
* icon="0" (1 = fauteuil roulant, 2 = déficience visuelle)
* font="1" (0 = désactiver cette option)
* linespacing="1" (0 = désactiver cette option)
* justification="1" (0 = désactiver cette option)
* contrast="1" (0 = désactiver cette option)
* image="1" (0 = désactiver cette option)

Remarque : les valeurs indiquées sont celles utilisées par défaut si une option est omise. Sans option, l’appel équivaut donc à :

```xml
{{tpl:AccessConfig title="Paramètres d’accessibilité" icon="0" font="1" linespacing="1" justification="1" contrast="1" image="1"}}
```

## Assistance

[Code source et suivi des problèmes](https://github.com/franck-paul/a11yConfig)

## Contraste renforcé ou inversé dans l’administration Dotclear

* Il est recommandé de désactiver la coloration syntaxique de l’éditeur de thème (voir « Mes préférences » > « Mes options » > « Autres options » > « Coloration syntaxique »), faute de quoi le texte sélectionné et le curseur ne seront pas visibles.

* Cette option ne s’applique pas à CKEditor. Pour modifier du HTML, repassez si nécessaire à l’éditeur historique (voir « Mes préférences » > « Mes options » > « Édition »).

* Dans ce mode, les boutons de la barre d’outils de l’éditeur historique sont remplacés par leur équivalent textuel.

## Compilation des feuilles de style Sass en CSS

Pour compiler les sources Sass en CSS final compressé, exécutez la commande suivante depuis le répertoire racine du plugin :

```bash
sass -s compressed --no-source-map  ./scss:./css
```

## Création du paquet

Pour créer le paquet du plugin Dotclear 2 avec l’outil fourni par Dotclear :

```bash
cd plugins/a11yConfig
../../build-tools/build-module.sh
```

## Licence

Voir le fichier LICENCE fourni avec le plugin.
