Welcome to the djangomediaGitHub.com wiki!
 how to save media_file of django how to save browser uploaded pic in our media_file
  setting.py
MEDIA_URL = '/media/'
MEDIA_ROOT=os.path.join(BASE_DIR,'media/')
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR,'templates')],
 *****in project urls.py******
import these libirary
from django.conf.urls.static import static
from django.conf import settings

write it end of url path
    ]+ static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)  
 in view.py
from fileinput import filename
from django.core.files.storage import FileSystemStorage
import these both in our view.py
now read data from data base to html in view.py
     return resp
    elif request.method=='POST' and request.FILES['myfile']:
        if 'btnaddproduct' in request.POST:
           # prod=product_details()
            myfile=request.FILES['myfile']
            fs=FileSystemStorage()
            filename=fs.save(myfile.name,myfile)
            url=fs.url(filename)
            new_file=product_details(
                product_name=request.POST['productname'],               
                url_slug=request.POST['urlslug'],


  resolution=request.POST['resolution'],
                featured_product=request.POST['featuredproduct'],
                image=url

            )
            new_file.save()
            return  HttpResponse('image uploaded')
  in down write image=url
    image=models.URLField(max_length=500,null=True,blank=True)
use url field for image option

in html use image as this name name="myfile"
  <label class="form-label">Images</label>
                        <input type="file" name="myfile"  required="" id="id_image">    
 run migrate 
and makemigrations
and runserver the all will be done

