# Changelog

## 8.1 — 2026-11-07

- Use getter methods rather than widget properties as far as possible
- Cope with RTL
- Use Html/Form/Note rather than Para when it is applicable
- Enforces some verification before registering module

## 8.0 — 2026-08-03

- Avoid using magic methods for user preferences and blog settings (2.39+)
- Review icon colors (DC 2.39+)

## 7.4 — 2026-05-06

- lib update

## 7.3 — 2026-04-15

- DA -&gt; DC

## 7.2 — 2025-10-11

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.1 — 2025-09-22

- Use backend services rather than static calls

## 7.0 — 2025-09-07

- DC 2.36 compliance

## 6.4 — 2025-08-04

- Switch order of appearance (now comes second) and position (now comes first) in parameters

## 6.3 — 2025-08-04

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 6.2 — 2025-08-04

- Adjust icons color for light/dark color-scheme (using a transparent background color)

## 6.1 — 2025-06-01

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 6.0 — 2025-05-04

- Use Helper\Html\Form\Span rather than Text('span',…)

## 5.6 — 2025-04-20

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.5 — 2025-02-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.4 — 2024-09-16

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.3 — 2024-07-04

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.2 — 2024-03-04

- Better this way
- Cope with required fields

## 5.1 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- Avoid magic method as far as possible
- 2.28 compliance
- Use match rather than switch

## 4.0 — 2023-08-23

- Dotclear 2.27 compliance, PHP 8.1+

## 3.3.1 — 2023-06-27

- Add local static $init variable

## 3.3 — 2023-06-20

- Use dcCore::app()-&gt;adminurl-&gt;redirect() rather than Http::redirect()

## 3.2 — 2023-06-15

- Add void Install.php

## 3.1.5 — 2023-06-12

- Don't do things in frontend if plugin disabled

## 3.1.4 — 2023-05-27

- Fix form

## 3.1.3 — 2023-05-23

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 3.1.2 — 2023-05-22

- Minify fix

## 3.1.1 — 2023-05-19

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 3.1 — 2023-05-13

- Add direct actions
- Use My::checkContext()
- Add Uninstall.php

## 3.0 — 2023-05-04

- Prepare 2.26
- 2.25+ is required
- Prepare 2.25

## 2.2 — 2022-12-18

- 2.24 compliance

## 2.1 — 2022-12-01

- Use minified version of CSS/Js

## 2.0 — 2022-11-27

- Fix notice on first install

## 1.8 — 2022-11-18

- 2.24 compliance
- Update lib
- Forgot this one

## 1.7 — 2022-08-15

- Replace PNG plugin icon to SVG one
- Update default branch in _define.php for alternative repository
- Add alternative repository

## 1.6 — 2021-08-06

- Dotclear 2.19 compliance
- Update access42 lib

## 1.5 — 2020-02-28

- Cope with Dotclear popup windows
- More compact code but still readable? May be, may be not…
- Use ES6 arrow function
- JS refactoring
- Activate a11yConfig by default in administration (suggestion from Bernard)

## 1.4 — 2020-01-21

- First public release (1.4)
- Update README for the new template tag
- Add template tag {{tpl:AccessConfig […]}}
- Use constants rather than numeric values for positions and icons
- Update README
- Fix plugin permissions in order to allow its usage in admin (usage) for everybody and on blog (contentadmin) for blog's admins
- Add access to user prefs settings (displayed in plugin management)
- Switch from CSS to Sass for stylesheets
- Autres correctifs et améliorations.

## 1.3 — 2020-01-09

- Apply Access42 library to the Dotclear administration (user pref)
- Do not display icons if inverted or high contrast, or if image should be replaced by text
- Create README.md
- Create LICENSE
- Use classList.add(…) rather than className += …
- No more useful (thank's Bernard for report)

## 1.2 — 2019-12-27

- Add icon appearance option for button (wheelchair or visual deficiency)
- Code cleaning and refactoring

## 1.1 — 2019-12-23

- Add header/footer automatic injection
- Remove plugin settings from Blog parameters page
- Short notation for array
- Remove debug specific code
- Add widget capability
- Add activation in blog parameters' page as an alternative
- Setting default value for current blog is not necessary as we have a registered default value for the platform
- Use short notation for array
- Autres correctifs et améliorations.

## 1.0 — 2019-10-31

- Le squelette du plugin a11yConfig
