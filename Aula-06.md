**# Relational Model**

Iha Aula ida ne'e, ita kria Model Categoria no Project nebe sei iha relasaun ho Model Portfolio.

#Model Categoria 
class Categoria(models.Model):
    naran = models.CharField(max_length=30)
    
    def __str__(self):
        template = '{0.naran}'
        return template.format(self) 

#Model Project
class Project(models.Model):
    portfolio = models.OneToOneField(Portfolio,on_delete=models.CASCADE,related_name='portfolio')
    cat = models.ForeignKey(Categoria,on_delete=models.CASCADE)
    naran = models.CharField(max_length=100)
    data_hahu = models.DateField()
    data_remata = models.DateField()
    status = models.CharField(choices=[('Inisiu','Inisiu'),('Prosesu Hela','Prosesu Hela'),('Finalizadu','Finalizadu')],max_length=20,default='Inisiu')


    def __str__(self):
        template = '{0.naran} | {0.status}'
        return template.format(self)

Iha Model Project mak ita iha relasaun ho Model Categoria no Portfolio.
relasaun ho Portfolio ho tipo One to One nunee deklara (OneToOneField):
    portfolio = models.OneToOneField(Portfolio,on_delete=models.CASCADE,related_name='portfolio')

relasaun ho categoria ho tipo One to Many nunee deklara (ForeignKey):
    cat = models.ForeignKey(Categoria,on_delete=models.CASCADE)
    

Ita mos aumenta tan field status no enderesu_url iha Model Portfolio nune'e ita nia model Portfolio sai hanesan:

class Portfolio(models.Model):
    titulu = models.CharField(max_length=50)
    deskrisaun = models.CharField(max_length=225)
    imajen = models.ImageField(upload_to='portfolio',null=True,blank=True)
    status = models.BooleanField(default=False)
    enderesu_url = models.CharField(max_length=100,null=True,blank=True)

    def __str__(self):
        template = '{0.titulu}'
        return template.format(self)

Hafoin Kria Model rua no aumenta field iha Model Portfolio. Signifika ita halo mudansa ba Model nune'e ita presija halo migrasaun ba Database nune'e bele atualiza mudansa sira ne'e ba iha Database. Ho komanda :
    python manage.py makemigrations
    
    python manage.py migrate

Atu Model rua ne'ebe foun (Categoria no Project) mos mosu iha Admin Panel ita presija rejista liu husi file admin.py
Import uluk lai Model rua refere
    from main.models import Portfolio,Categoria,Project

tuir mai Rejista Model
    admin.site.register(Categoria)
    admin.site.register(Project)


Karik hotu ona ba Database. Tuir mai ita bele kontinua ho Queryset.
Loke fali Shell.
    python manage.py shell

Oinsa kria dadus categoria foun liu husi shell
primeiru tenki import Model sira ne'ebe iha ho maneira:
    from main.models import Portfolio,Categoria,Project

tuir mai queryset hodi kria categoria foun:
    dados_categoria = Categoria.objects.create(naran='Web Application')
tuir check dados_categoria hodi haree katak dados kria ona ka seidauk (bele mos hare liu husi admin panel)
    dados_categoria  