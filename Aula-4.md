Troka/muda templates tuir nesesidade
    
-deklara variavel no valor hodi mostra iha template
    -Deklara object ho naran context no tau informasaun sira iha object nia laran no bolu iha return

    def index(request):
        context = {
            'title':"Home Page",
        }
        return render(request,'index.html',context)

    -Halo maeira hanesan ba view seluk nafatin ho key mak title maibe valor diferente tuir pajina ida-idak
    
    def about(request):
        context = {
            'title':"Kona-ba Ha'u",
        }
        return render(request,'about.html',context)

-oinsa mostra informasaun ne'e haruku husi view ba iha template
    -key nebe deklara naran title nune'e iha file html ita sei bolu nia ho maneira
        {{title}}

    ezemplu :

             <title>Portfolio - {{title}}</title>

            - tau iha parte head husi html ou iha parte seluk template nian