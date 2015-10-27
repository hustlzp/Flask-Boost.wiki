**Attention**: [Flask-Uploads](https://bitbucket.org/leafstorm/flask-uploads/) do not support Python 3.x, so you have to work with Python 2.x.

###Config

Create directory `uploads/` in root path.

Add codes below to `config/default.py`:

```py
# Uploadsets config
UPLOADS_DEFAULT_DEST = "%s/uploads" % PROJECT_PATH
UPLOADS_DEFAULT_URL = "%s/uploads/" % SITE_DOMAIN
```

Add codes below to `config/production.py`:

```py
# Upload set config
UPLOADS_DEFAULT_URL = "%s/uploads/" % SITE_DOMAIN
```

###Init Flask-Uploads

Add codes below to `application/utils/uploadsets.py`:

```py
# coding: utf-8
import os
import uuid
from PIL import Image
from flask.ext.uploads import UploadSet, IMAGES, extension, ALL

# UploadSets
avatars = UploadSet('avatars', IMAGES)


def process_user_avatar(file_storage, upload_set, border):
    """Center clipping, resize and then save the avatar."""
    image = open_image(file_storage)
    image = center_crop(image)
    image = resize_square(image, border)
    ext = extension(file_storage.filename)
    return save_image(image, upload_set, ext)


def open_image(file_storage):
    """Open image from FileStorage."""
    image = Image.open(file_storage.stream)
    # See: https://github.com/smileychris/easy-thumbnails/issues/95
    if image.format == 'JPEG' and image.mode != "RGB":
        image = image.convert("RGB")
    return image


def save_image(image, upload_set, ext):
    """Save image with random filename and original ext."""
    filename = '%s.%s' % (random_filename(), ext)
    dir_path = upload_set.config.destination

    if not os.path.isdir(dir_path):
        os.mkdir(dir_path)
    path = os.path.join(dir_path, filename)
    image.save(path)
    return filename


def center_crop(image):
    w, h = image.size
    if w > h:
        border = h
        avatar_crop_region = ((w - border) / 2, 0, (w + border) / 2, border)
    else:
        border = w
        avatar_crop_region = (0, (h - border) / 2, border, (h + border) / 2)
    return image.crop(avatar_crop_region)


def resize_square(image, border):
    return image.resize((border, border), Image.ANTIALIAS)


def random_filename():
    return str(uuid.uuid4())
```

Add codes below to `application/__init__.py`:

```py
def register_uploadsets(app):
    """Register UploadSets."""
    from flask.ext.uploads import configure_uploads
    from .utils.uploadsets import avatars

    configure_uploads(app, (avatars))
```

and call `register_uploadsets` in `create_app`.

Add `'/uploads': os.path.join(app.config.get('PROJECT_PATH'), 'uploads')` to `app.wsgi_app = SharedDataMiddleware(app.wsgi_app, {})` in `application/__init__.py` in both development and production codes.

###Usage

So you can use it like this:

```py
from ..utils.uploadsets import avatars

# do something
```