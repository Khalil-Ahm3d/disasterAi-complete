# UI fixes

Root cause of most problems: `ui/theme.py` produced `:root{{--page:...}}` (doubled braces), so the browser ignored every
colour variable. Buttons became white-on-white, borders black, charts had the wrong text colour in dark mode, and the
toolbar icon turned into a solid square.

* theme.py: variable block fixed; toolbar icon fill rule removed; radio, help icon, dropdown and metric-delta styling;
  two-up metrics on phones.
* charts.py: gauge title/"100" no longer clipped; dark-mode gauge colours; readable bar labels.
* app.py: Appearance switch moved to the sidebar (it floated over the page header); "Highest score" shows the city in its label.
