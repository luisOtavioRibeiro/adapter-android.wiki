CLASSE: TipoContaAdapter
package risa.astra.com.br.risaapp.components;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;
import android.widget.TextView;

import java.util.List;

import risa.astra.com.br.risaapp.R;
import risa.astra.com.br.risaapp.domain.TipoConta;
import risa.astra.com.br.risaapp.domain.TipoProduto;

/**
 * Created by Luis Otavio Ribeiro on 21/07/2016.
 */
public class TipoContaAdapter extends BaseAdapter

    {

        Context context;
        List<TipoConta> tipocontas;

        public TipoContaAdapter(Context context, List<TipoConta> tipocontas) {
        this.context = context;
        this.tipocontas = tipocontas;
    }

        @Override
        public int getCount() {
        return tipocontas.size();
    }

        @Override
        public Object getItem(int position) {
        return tipocontas.get(position);
    }

        @Override
        public long getItemId(int position) {
        return tipocontas.get(position).getId();
    }

        @Override
        public View getView(int position, View convertView, ViewGroup parent) {
            TipoConta tipoconta = tipocontas.get(position);
        ViewHolder holder = null;
        if(convertView == null){
            convertView = LayoutInflater.from(context).inflate(R.layout.list_tipos_contas_item, null);
            holder = new ViewHolder();
            holder.txtNomeTipoConta = (TextView) convertView.findViewById(R.id.txtNomeTipoConta);


            convertView.setTag(holder);
        } else{
            holder = (ViewHolder) convertView.getTag();
        }

        holder.txtNomeTipoConta.setText(tipoconta.getNomeTipoConta());

        return convertView;

    }

    }




CLASSE: TiposContasActivity

package risa.astra.com.br.risaapp.interfaces.tiposContas;

import android.content.DialogInterface;
import android.content.Intent;
import android.os.Bundle;
import android.support.annotation.NonNull;
import android.support.design.widget.FloatingActionButton;
import android.support.v7.app.AppCompatActivity;
import android.text.Editable;
import android.text.TextWatcher;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.view.ViewStub;
import android.view.WindowManager;
import android.widget.AdapterView;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ListView;
import android.widget.SearchView;
import android.widget.Toast;

import org.greenrobot.eventbus.EventBus;
import org.greenrobot.eventbus.Subscribe;
import org.greenrobot.eventbus.ThreadMode;

import java.util.List;

import risa.astra.com.br.risaapp.R;
import risa.astra.com.br.risaapp.components.BandeiraAdapter;
import risa.astra.com.br.risaapp.components.DialogFactory;
import risa.astra.com.br.risaapp.components.TipoContaAdapter;
import risa.astra.com.br.risaapp.domain.Bandeira;
import risa.astra.com.br.risaapp.domain.TipoConta;
import risa.astra.com.br.risaapp.events.Bandeira.BandeiraActEvent;
import risa.astra.com.br.risaapp.events.TipoContas.TipocontasActEvent;
import risa.astra.com.br.risaapp.interfaces.EstadosCidades.CadastrarCidades;
import risa.astra.com.br.risaapp.interfaces.bandeira.CadastrarBandeira;
import risa.astra.com.br.risaapp.interfaces.cadastros.CadastrosActivity;
import risa.astra.com.br.risaapp.relatorios.Rel_Bandeira;
import risa.astra.com.br.risaapp.relatorios.Rel_tipo_contas;
import risa.astra.com.br.risaapp.repository.BandeiraRepository;
import risa.astra.com.br.risaapp.repository.TipoContaRepository;
import risa.astra.com.br.risaapp.utils.ActivityUtils;
import roboguice.RoboGuice;
import roboguice.activity.RoboActionBarActivity;
import roboguice.inject.ContentView;
import roboguice.inject.InjectView;
@ContentView(R.layout.act_tipos_contas)
public class TiposContasActivity extends RoboActionBarActivity {
    static {
        RoboGuice.setUseAnnotationDatabases(false);
    }
    private FloatingActionButton fab_tipoconta;
    //Ultilizado em Logs
    public static final String TAG = "TipocontaActivity";
    @InjectView(R.id.lstTiposContas)
    public ListView lstTiposContas;
    public List<TipoConta> tipocontas;
    public TipoContaRepository repository;
    public TipoContaAdapter adapter;
    public TipoConta tipoconta;
    public TipoContaRepository tipocontaRepository;
    private View mInflated = null;
    private ViewStub mViewStub = null;
    private boolean mViewStubVisible= false;
    private Button btnRelatorioTipoConta,btnFiltrosTipoConta,btnnovoTipoConta;
    EditText txtbuscatipoconta;

    @Override
    //Ao abrir tela metodo é executado,seta o button no menu bar
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.act_tipos_contas);
        //Action bar = exibe os dados de cabecalho
        configureActionBar();
        //Carrega lista cidade do adapter e metodos
        configureListTipoConta();
        setListItemClickListener();
        //Inflar Filtro
        btnnovoTipoConta         = (Button)   findViewById(R.id.btnNovoTiposContas);
        btnRelatorioTipoConta    = (Button)   findViewById(R.id.btnRelatorioTiposContas);
        btnFiltrosTipoConta      = (Button)   findViewById(R.id.btnFiltroTiposContas);
        mViewStub = (ViewStub) findViewById(R.id.viewStubFiltroTipos_contas);
        //desabilitar qualquer edit ao abrir o aplicativo
        this.getWindow().setSoftInputMode(WindowManager.LayoutParams.SOFT_INPUT_STATE_HIDDEN);
        fab_tipoconta = (FloatingActionButton) findViewById(R.id.fab_Tipos_contas);
        fab_tipoconta.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                ActivityUtils.changeActivity(TiposContasActivity.this, CadastrarTiposContas.class);
            }
        });
        btnnovoTipoConta.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                ActivityUtils.changeActivity(TiposContasActivity.this, CadastrarTiposContas.class);}
        });
        btnRelatorioTipoConta.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                ActivityUtils.changeActivity(TiposContasActivity.this, CadastrarTiposContas.class);}
        });
        //Btn Filtro
        btnFiltrosTipoConta.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                //mostrar layout pesquisa
                mViewStub = (ViewStub) findViewById(R.id.viewStubFiltroTipos_contas);
                mInflated = mViewStub.inflate();
                mInflated.setVisibility(View.VISIBLE);
                mViewStubVisible = true;
                //setar mudança icones filtro
                iconeButtonFiltros();
            }});}


    private void iconeButtonFiltros() {
        if (btnFiltrosTipoConta != null) {
            if (mViewStubVisible) {
                btnFiltrosTipoConta.setCompoundDrawablesWithIntrinsicBounds(0, 0,R.drawable.collapse25, 0);
            } else {
                btnFiltrosTipoConta.setCompoundDrawablesWithIntrinsicBounds(0, 0, R.drawable.expand25, 0);}

        }
        setViewsFiltrosTipoConta();}


    //setar filtro,e atualizar edit text de acordo com o parametro da pesquisa
    private void setViewsFiltrosTipoConta() {
        // mInflated = mViewStub.inflate();
        txtbuscatipoconta = (EditText) mInflated.findViewById(R.id.txtbuscatipodeconta);
        txtbuscatipoconta.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence s, int start, int count, int after) {}
            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {}
            @Override
            public void afterTextChanged(Editable s) {
                //Enviar eventos
                EventBus.getDefault().postSticky(new TipocontasActEvent(txtbuscatipoconta.getText().toString()));
                //carregar Listview de acordo com o parametro atualizado
                configureListTipoConta();
            }});

    }
    //metodo de pesquisa / inclue parte em repository

    public void pesquisatipoconta(View view) {

        EventBus.getDefault().postSticky(new BandeiraActEvent(txtbuscatipoconta.getText().toString()));
        configureListTipoConta();

    }

    //Ao abrir tela metodo é executado,seta o button no menu bar
    private void configureActionBar() {
        getSupportActionBar().setHomeButtonEnabled(true);
        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        getSupportActionBar().setTitle("APP RISA - TIPO CONTA");
        //  getSupportActionBar().setSubtitle("CONSULTA E BUSCA DE TIPO DE CONTAS");
    }
    //Carrega lista cidade do adapter
    private void configureListTipoConta() {
        repository = new TipoContaRepository(this);
        tipocontas= repository.todos();
        adapter = new TipoContaAdapter(this, tipocontas);
        lstTiposContas.setAdapter(adapter);
        //View header = getLayoutInflater().inflate(R.layout.list_cidades_header, null);
        // lstCidades.addHeaderView(header);
    }

    private void setListItemClickListener() {
        lstTiposContas.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                final long idTipoConta = tipocontas.get(position).getId();
                DialogFactory.optionDialog(TiposContasActivity.this, getOptions(), itemClick(idTipoConta)).show();
            }
        });}
    // texto do Dialog (ver classe DialogFactory)
    private CharSequence[] getOptions() {
        return new CharSequence[]{
                getString(R.string.editar),
                getString(R.string.remover)};}
    //item do Dialog (ver classe DialogFactory)
    @NonNull
    private DialogInterface.OnClickListener deleteClick(final long index) {
        return new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                removerTipoConta(index);
            }};}
    private DialogInterface.OnClickListener itemClick(final long idTipoConta) {
        return new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int item) {
                switch (item) {
                    case 0:
                        editarTipoConta(idTipoConta);
                        break;
                    case 1:
                        DialogFactory.deleteDialog(TiposContasActivity.this, R.string.mensagem_exclusao_tipo_conta,
                                deleteClick(idTipoConta)).show();
                        break;
                }}
        };}
    //Evento remover  - Referencia em repository,dar refresh Activity, logo depois de encerrar
    private void removerTipoConta(long id) {
        tipocontas.remove(id);
        repository.remover(id);
        ActivityUtils.refreshActivity(this);
    }
    //Evento editar  - Referencia em repository,dar refresh Activity, logo depois de encerrar
    private void editarTipoConta(Long id) {
        Intent intent = new Intent(this, CadastrarTiposContas.class);
        intent.putExtra("TIPOCONTA_ID", id);
        ActivityUtils.changeActivity(this, intent);
    }
    // Ao abrir R.id.home, Ao abrir R.id.add_cidade evento de button
    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case android.R.id.home:
                ActivityUtils.changeActivity(this, CadastrosActivity.class);
                break;
            case R.id.add_tipo_contas:
                ActivityUtils.changeActivity(this, CadastrarTiposContas.class);
                break;
            case R.id.filtrotipo_contas:
                //enviar envento limpando a pesquisa
                onDestroyPesquisa();
                ActivityUtils.changeActivity(this, TiposContasActivity.class);
                break;}
        return true;}
    //se botão de retornar a tela anterior
    @Override
    public void onBackPressed() {
        ActivityUtils.changeActivity(this, CadastrosActivity.class);
    }   @Override
    public void onStop(){
        EventBus.getDefault().unregister(this);
        super.onStop();
    }
    @Override
    public void onDestroy(){
        EventBus.getDefault().unregister(this);
        super.onDestroy();
    }
    @Override
    public void onStart(){
        super.onStart();
        EventBus.getDefault().register(this);
    }
    //INFLAR ESTADO


    // Evento Bus GREEN
    @Subscribe(sticky = true,threadMode =  ThreadMode.MAIN)
    public void onMessageEvent (TipocontasActEvent event){
        //  txtbuscabandeira.setText(event.gettxtbuscabandeira());

    }
    //busca  Menu Item
    SearchView.OnQueryTextListener listener = new SearchView.OnQueryTextListener() {
        @Override
        public boolean onQueryTextSubmit(String query) {
            return false;
        }
        @Override
        public boolean onQueryTextChange(String newText) {
            //newText is text entered by user to SearchView
            Toast.makeText(getApplicationContext(), newText, Toast.LENGTH_LONG).show();
            return false;
        }
};
@Override
public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.menu_tipo_contas, menu);
        return true;
        }
//ao limpar filtro pesquisa
public void  limparfiltroTipoConta(View view) {
        //mViewStub.setVisibility(View.INVISIBLE);//INVISIVEL
        mViewStub.setVisibility(View.GONE);//FECHAR
        mViewStubVisible = false;
        ActivityUtils.changeActivity(this, TiposContasActivity.class);
        this.overridePendingTransition(R.anim.padrao, R.anim.padrao);
        }
public void sair_TipoConta(View view) {
        ActivityUtils.changeActivity(this, TiposContasActivity.class);
        this.overridePendingTransition(R.anim.padrao, R.anim.padrao);
        }
//Abrir Relatorios
public void relatorio_TipoConta(View view) {
        ActivityUtils.changeActivity(this, Rel_tipo_contas.class);
        this.overridePendingTransition(R.anim.padrao, R.anim.padrao);
        }
    public void onDestroyPesquisa(){
        String  txtbuscatipoconta = "";
        EventBus.getDefault().postSticky(new TipocontasActEvent(txtbuscatipoconta));
    }

}

