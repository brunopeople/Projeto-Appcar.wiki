 A pagina de cadastro é a pagina onde o usuário ao escolher o seu carro ele terá disponível informações do carro que foi escolhido como foto, preço de compra, ano de fabricação e modelo. Se o usuário quiser pode fazer a adição de acessórios como pneus ads, ar-condicionado e Freios abs e com adição de cada acessório o preço final do carro será alterado e mostrará o preço total. Logo após confirmar sua escolha o usuário irá marcar o data onde ele quiser agendar o seu Test-Drive. 

cadastro.ts

 `import { Component } from '@angular/core';
import { IonicPage, NavController, NavParams, AlertController, Alert } from 'ionic-angular';
import {Carro} from '../../modelos/carro';
import {AgendamentosServiceProvider} from '../../providers/agendamentos-service/agendamentos-service';
import {HomePage} from '../home/home';
import {AgendamentoDaoProvider} from '../../providers/agendamento-dao/agendamento-dao';
import {Agendamento} from '../../modelos/agendamento';
import {Vibration, VibrationOriginal} from '@ionic-native/vibration';

@IonicPage()
@Component({
  selector: 'page-cadastro',
  templateUrl: 'cadastro.html',
})

export class CadastroPage {

public carro: Carro;
public precoTotal: number;

public nome: string = '';
public endereco: string = '';
public email: string = '';
public data: string = new Date().toISOString();

private _alerta: Alert;

  constructor(public navCtrl: NavController,
  public navParams: NavParams,
  private _alertCtrl: AlertController,
  private _agendamentosService: AgendamentosServiceProvider,
    private _agedamentoDao: AgendamentoDaoProvider,
    private _vibration: VibrationOriginal) {
    this.carro = this.navParams.get('carroSelecionado');
    this.precoTotal = this.navParams.get('precoTotal');
    }


    agenda(){
      if (!this.nome || !this.endereco || !this.email) {

        this._vibration.vibrate(500);
      
        this._alertCtrl.create({
          title: 'Preenchimento obrigatorio',
          subTitle: 'Preencha todos os campos!',
          buttons: [
            {text: 'ok'}
          ]
        }).present();

        return;
      }

      let agendamento: Agendamento = {
      nomeCliente: this.nome,
      enderecoCliente: this.endereco,
      emailCliente: this.email,
      modeloCarro:this.carro.nome,
      precoTotal: this.precoTotal,
      confirmado: false,
      enviado: false,
      data: this.data
      };

      this._alerta = this._alertCtrl.create({
      title: 'Aviso',
      buttons:[
      {
        text: 'ok',
        handler:() => {
          this.navCtrl.setRoot(HomePage);
        }
       }
      ]
    });

      let mensagem = '';

      this._agedamentoDao.ehDuplicado(agendamento)
          .mergeMap(ehDuplicado => {
            if(ehDuplicado){
              throw new Error('Agendamento Existente!');
            }

            return this._agendamentosService.agenda(agendamento)
          })
           .mergeMap((valor) =>{
  
           let observable = this._agedamentoDao.salva(agendamento);
           if(valor instanceof Error){
             throw valor;
           }

        return observable;
      })
      .finally(
        ()=> {
          this._alerta.setSubTitle(mensagem);
          this._alerta.present();
        }
      )
      .subscribe(
        () => mensagem = 'Agendamento Realizado!',
        (err:Error) => mensagem = err.message 
      );
    }

  }
`