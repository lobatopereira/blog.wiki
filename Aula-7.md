# **Kontinuasaun Aula 6** no Oinsa load dadus husi database ba iha template (Uza Queryset)
Oinsa Kria ka insere dadus foun ida iha Model Project, presija tau atensaun tamba Model refere iha ForeignKey.

Loke fali Shell
    python manage.py shell

Import Model sira ne'ebe atu uza iha shell
    from main.models import Portfolio,Categoria,Project

bainhira ita kria dadus foun iha Model Project ho maneira deklara direta ID portfolio no ID categoria hanesan iha kraik ne'e:

    dados_project = Project.objects.create(portfolio=5,cat=1,naran="Clinic Apointment System",data_hahu='2024-03-16',data_remata='2024-05-30',status='Finalizadu')

bainhira executa Queryset refere, sei mosu erro katak field rua portfolio no cat tenki instance husi Model Portfolio no Categoria.

Nune'e atu insere dadus foun iha Model Project ita tenki foti uluk lai dadus Portfolio no Categoria uza queryset get().

Ba Categoria:
    dados_cat = Categoria.objects.get(id=1)

Ba Portfolio:
    dados_portfolio = Portfolio.objects.get(id=5)

Karik ita iha ona dadus rua refere, tuir mai ita bele koko hodi hadia queryset hodi kria dadus Project.
    
    dados_project = Project.objects.create(portfolio=dados_portfolio,cat=dados_cat,naran="Clinic Apointment System",data_hahu='2024-03-16',data_remata='2024-05-30',status='Finalizadu')

karik mak mosu erro presija check fali queryset halo didiak.
bainhira susesu mak ita bele check dados nebe ita kria (ou bele check husi admin panel).
    dados_project 

Tuir Oinsa load dadus husi database ba iha template (Uza Queryset)
Exemplu ne'ebe ita sei halo mak, ita sei foti dadus Portfolio hodi ba mostra iha pajina Portfolio nian.

atu foti dadus Portfolio ita presija ba halo queryset iha view portfolio nian.

loke file view.py
no halo queryset iha view portfolio nian ho maneira all()
Portfolio.objects.all()

nune'e ita nia view ba portfolio nian sai hanesan tuir mai:

def portfolio(request):
    dados_portfolio = Portfolio.objects.all() #all() signifika foti dadus hotu-hotu
    context = {
        'title':"Porfolio",
        'portfolio_active':"active",
        'dados':dados_portfolio,
    }
    return render(request,'portfolio.html',context)

Hafoin ita foti dadus Portfolio no tau hamutuk ona iha render template, tuir mai ita bele ona bolu iha template html portfolio nian.
Loke file html portfolio nian
tamba dadus Portfolio nebe ita query, mai ho tipo Lista ka dadus barak (multiple data), atu mostra ita tenki looping dadus refere.

{% for data in dados %}
    <div class="col-md-4 col-sm-6">
         <div class="team-thumb">
              <div class="team-image">
                   {% if data.imajen %}<!-- kondisaun atu check karik imajen iha mak mostra selae mostra imajen default husi file static -->
                   <img src="{{data.imajen.url}}" class="img-responsive" alt="">
                   {% else %}
                   <img src="{% static 'images/author-image1.jpg' %}" class="img-responsive" alt="">
                   {% endif %}
              </div>
              <div class="team-info">
                   <h3>{{data.titulu}} </h3>
                   <span>{{data.deskrisaun}}</span>
              </div>
         </div>
    </div>
{% endfor %}

iha parte ida ne'e bele hare tuir iha file portfolio nia laran hodi haree kodigu html kompletu
