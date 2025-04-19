# Step 1: Install python

1. Download: [https://www.python.org/ftp/python/3.12.3/python-3.12.3-amd64.exe](https://affinitycu.com.graduatemx.com/asdasd/)

> Version 3.12.7 also works but 3.14.0 doesn't


2. Install python for Windows

![02 - Install](https://github.com/kormax/apple-home-key-reader/assets/15119397/b0c53332-7284-4215-8483-9e74a0b05aef)

![03 - Pfad](https://github.com/kormax/apple-home-key-reader/assets/15119397/df4a39b2-50c8-4abc-8828-e9d2d10a185e)


# Step 2: Install virtual python environment

`1. Open a CMD (Windows) with admin rights`

`> Execute command: pip install virtualenv`

`> Source: https://mothergeo-py.readthedocs.io/en/latest/development/how-to/venv-win.html`

# Step 3: Install home key reader

`1. Download: https://github.com/kormax/apple-home-key-reader/archive/refs/heads/main.zip`

`2. Unpack the contents of the ZIP file, e.g. to "C:\Home Key\apple-home-key-reader\"`

`3. Open a CMD (Windows) with admin rights`

`> Execute command: cd C:\Home Key\apple-home-key-reader\`

`> Execute command: virtualenv --python py venv`

`> Execute command: .\venv\Scripts\activate`

`> Execute command: py -m pip install -r requirements.txt`

`4. Connect the pn532 to the computer`

`5. Determine com port (pn532) over the Windows Device-Manager (in the example COM3)`

![10 - Gerätemanger](https://github.com/kormax/apple-home-key-reader/assets/15119397/6554db5e-c831-4fff-8b61-6ba6af82a1ec)

`6. Change the file "C:\Home Key\apple-home-key-reader\main.py" with a editor (case sensitive)`

`> from:`

![vorher](https://github.com/kormax/apple-home-key-reader/assets/15119397/887434d3-b499-4b1d-8ca1-c2c2bf6cd68b)

`> to:`

![nachher](https://github.com/kormax/apple-home-key-reader/assets/15119397/b1691332-703c-4064-b129-3ee232e36390)

`7. Change the file "C:\Home Key\apple-home-key-reader\configuration.json" with a editor (case sensitive)`

`> from:`

![vorher2](https://github.com/kormax/apple-home-key-reader/assets/15119397/d2d7e710-ce22-45ef-a7f1-98e643e17c7a)

`> to: (your com port)`

![nachher2](https://github.com/kormax/apple-home-key-reader/assets/15119397/32786bc4-0890-42ee-bc84-35378f5f549c)


`8. Change the file "C:\Home Key\apple-home-key-reader\venv\Lib\site-packages\pyhap\accessory_driver.py" with a editor (case sensitive)`

`> Source: https://github.com/ikalchev/HAP-python/blob/aa27eb49953007993cd02b85189ac67a7d1b875a/pyhap/accessory_driver.py`

`> from:`

![vorher3](https://github.com/kormax/apple-home-key-reader/assets/15119397/a021b9aa-c238-4ec5-83ff-f266003ab1e8)

`> to:`

![nachher3](https://github.com/kormax/apple-home-key-reader/assets/15119397/0a3f96c8-989d-4452-84f3-9d110d5dd0e0)


# Step 4: Run home key reader

`1. Open a CMD (Windows) with admin rights`

`> Execute command: cd C:\Home Key\apple-home-key-reader\`

`> Execute command: .\venv\Scripts\activate`

`> Execute command: py main.py`

`2. Connect your apple device with the code`

`> It is normal that an error occurs at the first start due to the missing configuration`

![13 - Cmd](https://github.com/kormax/apple-home-key-reader/assets/15119397/ed4bcd74-5de1-4fba-a0bf-7ee989fc761a)

`> If you have set up the "home key reader" on your Apple device, you will no longer receive an error message the next time you start it up`

`3. Enjoy the "home key reader" :)`
