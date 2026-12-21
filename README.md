EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using HTML, CSS, and JavaScript.

DESIGN STEPS:

Step 1:
Clone the GitHub repository.

Step 2:
Configure Django (`calculator_project`) and set `ALLOWED_HOSTS = ['*']` in `settings.py`.

Step 3:
Use CSS Grid and a modern dark/indigo color scheme to create an attractive calculator layout.

Step 4:
Write JavaScript logic implementing **8 operations**: Addition (`+`), Subtraction (`-`), Multiplication (`×`), Division (`÷`), Modulo (`%`), Square (`x²`), Square Root (`√x`), and Reciprocal (`1/x`), along with Clear (`C`), Backspace, Sign Toggle (`±`), decimal support, divide-by-zero error handling, and keyboard shortcuts.

Step 5:
Validate the HTML, CSS, and JavaScript code.

Step 6:
Publish the website in Localhost.

PROGRAM:

- Project: `calculator_project/`
- App: `calculator/`
- View: `calculator_project/calculator/views.py`
- URLs: `calculator_project/calculator_project/urls.py`
- UI & Logic: `calculator_project/calculator/static/index.html`

### `calculator_project/calculator/views.py`
```python
from pathlib import Path
from django.http import FileResponse


def calculator_view(request):
    html_path = Path(__file__).resolve().parent / 'static' / 'index.html'
    return FileResponse(open(html_path, 'rb'), content_type='text/html; charset=utf-8')
```

OUTPUT:

<img width="1913" height="945" alt="image" src="https://github.com/user-attachments/assets/e474ec5a-4f89-40a3-a852-bf5bcbf19c58" />
<img width="1913" height="968" alt="image" src="https://github.com/user-attachments/assets/d80d33c2-3216-4a1d-9062-c859de8dda8b" />


Verified operations:
- Addition (`+`), Subtraction (`-`), Multiplication (`×`), Division (`÷`), Modulo (`%`)
- Square (`x²`), Square Root (`√x`), Reciprocal (`1/x`)
- Error handling for division by zero and square root of negative numbers
- Keyboard input support (`0-9`, `.`, `+ - * / %`, `Enter`, `Backspace`, `Esc`)

RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
