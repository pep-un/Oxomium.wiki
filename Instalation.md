## Pre-reqisit :  
you should have python v3.8+

on a Debian 11 system : 
```Shell
apt install python3 python3-pip python3-venv
```

## Oxomium instalation:
Not tested yet but it should be working like that : 

```Shell
git clone https://github.com/pep-un/Oxomium.git
chown -R www-data:www-data Oxomium
cd Oxomium
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

If you want to load the default data (ISO27001 and NIST Policy): 
```Shelll
python manage.py loaddata conformity/fixture/Template-Policy-ISO-27k1.yaml
python manage.py loaddata conformity/fixture/Template-Policy-NIST.yaml
```

## run the application:

For non-production usage
```Shell
python manage.py runserver
```

For production usage
Create a `.env` file at the root of the git repository and configure the following value : 
- `SECURITY_KEY` with a uniq key, a script avayable under misc folder
- `DEBUG` to `True`
- `ALLOWED_HOSTS` according to your configuration
- `SECURE_HSTS_INCLUDE_SUBDOMAINS` and `SECURE_HSTS_PRELOAD` to `True`

Check the configuration with `python manage.py check --deploy` and fix all warning.

```
pip install gunicorn
python manage.py collectstatic
```
deploy systemd unit file, enable and start the service.

## Check the installation

You should check this Django checklist to be sure to have a safe installation : https://docs.djangoproject.com/en/4.1/howto/deployment/checklist/  

If your instance is publicly accessible (should it be ?) you can use this online scanner : https://djcheckup.com/ 
