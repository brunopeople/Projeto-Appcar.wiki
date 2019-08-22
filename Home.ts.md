# Código Fonte

``

  ionViewDidLoad(){
    let loading = this._loadingCtrl.create({
      content: 'Carregando os carros...'
    });

    loading.present();

    this._carrosService.lista()
    .subscribe(
      (carros) => {
        this.carros = carros;
        loading.dismiss();
      },
        (err: HttpErrorResponse) => {
          console.log(err);

          loading.dismiss();

          this._alertCtrl.create({
            title: 'Falha na conexão de servidor',
            subTitle: 'Não foi possível carregar a lsita de carros. Tente novamente mais tarde!',
            buttons:[
              {text:'Ok'}
            ]
          }).present();
        }
    );
    
  }

    selecionaCarro(carro:Carro){
      console.log(carro);
      this.navCtrl.push(EscolhaPage.name,{
        carroSelecionado: carro
      });
    }
   }
``