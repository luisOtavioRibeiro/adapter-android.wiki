**CLASSE: TipoContaAdapter**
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


=========================================================================================================================

CLASSE: TiposContasActivity

**    //Carrega lista cidade do adapter**
    **private void configureListTipoConta() {**
        **repository = new TipoContaRepository(this);**
        **tipocontas= repository.todos();**
        **adapter = new TipoContaAdapter(this, tipocontas);**
        **lstTiposContas.setAdapter(adapter);**
        **//View header = getLayoutInflater().inflate(R.layout.list_cidades_header, null);**
        **// lstCidades.addHeaderView(header);**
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
  