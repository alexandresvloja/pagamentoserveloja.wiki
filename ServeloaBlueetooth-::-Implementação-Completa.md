## Variáveis utilizadas

Caso não queira implementar as _Views_, a biblioteca, já possui um _Dialog_, _Adapter_ para RecyclerView, _Layout_ para o item da RecyclerView e um _Layout_ renderizando todos os itens, podendo ser inflado em um _Dialog_ ou uma _Activity_. 

* Layout do item da RecyclerView

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <TextView
        android:id="@+id/item_rv_dispositivo_titulo"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="16dp"
        android:layout_marginTop="16dp" />

</LinearLayout>
```

O Layout que redenriza todas as Views, possui um _RelativeLayout_ utilizado para mostrar um _ProgressBar_ durante a pesquisa por dispositivos.

* Layout contendo todas as Views
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <RelativeLayout
        android:layout_width="match_parent"
        android:id="@+id/dialog_parear_dispositivos_layout_carregando"
        android:layout_height="wrap_content">

        <ProgressBar
            android:id="@+id/progressBar"
            style="?android:attr/progressBarStyle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_alignParentEnd="true"
            android:layout_alignParentRight="true"
            android:layout_alignParentTop="true" />

        <TextView
            android:id="@+id/dialog_parear_dispositivos_tv_carregando"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_alignParentLeft="true"
            android:layout_alignParentStart="true"
            android:layout_centerVertical="true"
            android:text="Procurando dispositivos..." />
    </RelativeLayout>

    <android.support.v7.widget.RecyclerView
        android:id="@+id/dialog_parear_dispositivos_rv_lista"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:clickable="true"
        android:orientation="vertical">

    </android.support.v7.widget.RecyclerView>

</LinearLayout>
```

Variáveis utilizadas na Activity:

```java
private String TAG;
private ServelojaBluetooth servelojaBluetooth;

// view dialogLista
private MaterialDialog dialogListaDispositivos;
private RecyclerView dialogListaDispositivosRv;
private AdapterRvListaDispositivos adapterRvListaDispositivos;
private ArrayList<BluetoothDevice> arrayListaDispositivo;
private RelativeLayout dialogListaDispositivosRlCarregando;

// views
private FloatingActionButton fab;
private ImageView ivStatusPinpadOn;
private ImageView ivStatusPinpadOff;
private TextView tvStatusPinpad;
```

Inicialização da Activity

```java
public class TransacaoPinpadActivity extends AppCompatActivity implements StatusBluetoothListener {

    Variáveis 
    ...

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_transacao_pinpad);
        TAG = getClass().getSimpleName();

        fab = (FloatingActionButton) findViewById(R.id.fab);
        ivStatusPinpadOn = (ImageView) findViewById(R.id.ac_trans_iv_status_pinpadOn);
        ivStatusPinpadOff = (ImageView) findViewById(R.id.ac_trans_iv_status_pinpadOff);
        tvStatusPinpad = (TextView) findViewById(R.id.ac_trans_tv_status_pinpad);
        layoutFinalizarCompra = (LinearLayout) findViewById(R.id.ac_trans_layout_finalizar_transacao);

        // inicia as configurações da RecyclerView
        setupRecyclerViewListaDispositos();

        servelojaBluetooth = new ServelojaBluetooth(this);
        servelojaBluetooth.setStatusBluetoothListener(this);
        servelojaBluetooth.iniciarServicoBluetooth(true);

        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                procurarDispositivos();
            }
        });

    }

    /**
     * Define todos os parâmetros necessários para inicializar a RecyclerView
     * ArrayList, Adapter e Dialog
     */
    private void setupRecyclerViewListaDispositos() {
        dialogListaDispositivos = buildDialogListaDispositivos().build();
        View view = dialogListaDispositivos.getCustomView();
        dialogListaDispositivosRv = (RecyclerView)
                view.findViewById(br.com.servelojapagamento.R.id.dialog_parear_dispositivos_rv_lista);
        dialogListaDispositivosRlCarregando = (RelativeLayout)
                view.findViewById(br.com.servelojapagamento.R.id.dialog_parear_dispositivos_layout_carregando);
        dialogListaDispositivosRv.setHasFixedSize(true);
        LinearLayoutManager linearLayoutManager = new LinearLayoutManager(this);
        arrayListaDispositivo = new ArrayList<>();
        dialogListaDispositivosRv.setLayoutManager(linearLayoutManager);
        adapterRvListaDispositivos = new AdapterRvListaDispositivos(arrayListaDispositivo, this);
        dialogListaDispositivosRv.setAdapter(adapterRvListaDispositivos);
        dialogListaDispositivosRv.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));
    }

    /**
     * Criação do Dialog com suas configurações
     *
     * @return
     */
    private MaterialDialog.Builder buildDialogListaDispositivos() {
        return new MaterialDialog.Builder(this)
                .title("Selecione um dispositivo")
                .customView(br.com.servelojapagamento.R.layout.layout_dialog_parear_dispositivo, true)
                .positiveText("Pesquisar")
                .negativeText("Fechar")
                .onNegative(new MaterialDialog.SingleButtonCallback() {
                    @Override
                    public void onClick(@NonNull MaterialDialog dialog, @NonNull DialogAction which) {
                        servelojaBluetooth.pararProcuraDispositivo();
                        dialog.dismiss();
                    }
                })
                .dismissListener(new DialogInterface.OnDismissListener() {
                    @Override
                    public void onDismiss(DialogInterface dialog) {
                        servelojaBluetooth.pararProcuraDispositivo();
                    }
                })
                .onPositive(new MaterialDialog.SingleButtonCallback() {
                    @Override
                    public void onClick(@NonNull MaterialDialog dialog, @NonNull DialogAction which) {
                        if (servelojaBluetooth.iniciarProcuraDispositivos()) {
                            dialogListaDispositivosRlCarregando.setVisibility(View.VISIBLE);
                        }
                    }
                })
                .autoDismiss(false);
    }

    /**
     * Inicializa a procura por dispostivos
     */
    private void procurarDispositivos() {
        if (servelojaBluetooth.checkBluetoothAtivado()) {
            addDispositivosJaPareados();
            if (servelojaBluetooth.iniciarProcuraDispositivos()) {
                dialogListaDispositivosRlCarregando.setVisibility(View.VISIBLE);
                dialogListaDispositivos.show();
            }
        } else {
            servelojaBluetooth.solicitarAtivacaoBluetooth();
        }
    }

    /**
     * Durante a inicialização da RecyclerView, é adicionado em sua lista, os dispositivos já pareados
     */
    private void addDispositivosJaPareados() {
        Set<BluetoothDevice> pareados = servelojaBluetooth.getDispositivosPareados();
        arrayListaDispositivo.clear();
        for (BluetoothDevice pareado : pareados) {
            arrayListaDispositivo.add(pareado);
        }
        adapterRvListaDispositivos.atualizarLista();
    }

    /**
     * Antes de inserir o dispositivo na RecyclerView, é verificado se o mesmo já está incluso
     * @param dispositivo
     * @return
     */
    private boolean checkDispositivoAdicionado(BluetoothDevice dispositivo) {
        for (BluetoothDevice bluetoothDevice : arrayListaDispositivo) {
            if (dispositivo.getAddress().equals(bluetoothDevice.getAddress())) {
                return true;
            }
        }
        return false;
    }

    Ouvintes
    ...

    @Override
    public void onDispositivoEncontradoBluetooth(BluetoothDevice bluetoothDevice) {
        Log.d(TAG, "onDispositivoEncontradoBluetooth: " + bluetoothDevice.getName());
        if (!checkDispositivoAdicionado(bluetoothDevice)) {
            arrayListaDispositivo.add(bluetoothDevice);
            adapterRvListaDispositivos.atualizarLista();
        }
    }

    @Override
    public void onEstadoAlteradoBluetooth(int estadoAtual, int estadoAnterior) {
        Log.d(TAG, "onEstadoAlteradoBluetooth: ");
    }

    @Override
    public void onProcuraDispositivoFinalizadaBluetooth() {
        Log.d(TAG, "onProcuraDispositivoFinalizadaBluetooth: ");
        dialogListaDispositivosRlCarregando.setVisibility(View.GONE);
    }

}
```

## Pareando com a Pinpad

A biblioteca possui uma interface que é chamada quando algum dispositivo é seleciona na RecyclerView, _ClickRecyclerViewListener_. Quando o usuário seleciona um dispositivo, ele é passado para esse método abaixo:

```java
@Override
public void onClickDispositivo(BluetoothDevice bluetoothDevice) {

}
```

Para realizar a comunicação, é necessário chamar o método _ServelojaBluetooth.iniciarComunicacaoPinPad()_. Passando como parâmetro o dispostivo que deseja se comunicar e o Callback para obter a resposta da comunicação, e assim identificar se a comunicação foi realizada com sucesso. Este Callback é realizado através da interface _RespostaConexaoBlueetothPinpadListener_, onde envia a resposta para esse método abaixo:

```java
@Override
public void onRespostaConexaoBlueetothPinpad(boolean b, List<ErrorsEnum> list, String s) {
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Status " + b);
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Tamanho lista de erros " + list.size());
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Obserção " + s);
    if (b && servelojaBluetooth.checkPinpadConectado()) {
        Log.d(TAG, "onRespostaConexaoBlueetothPinpad: conexão efetuada com sucesso!");
    }
}
```

O processo de comunicação ficaria assim:

```java
@Override
public void onClickDispositivo(BluetoothDevice bluetoothDevice) {
    dialogListaDispositivos.dismiss();
    servelojaBluetooth.iniciarComunicacaoPinpad(bluetoothDevice, this);
}

@Override
public void onRespostaConexaoBlueetothPinpad(boolean b, List<ErrorsEnum> list, String s) {
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Status " + b);
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Tamanho lista de erros " + list.size());
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: Obserção " + s);
    if (b && servelojaBluetooth.checkPinpadConectado()) {
        Log.d(TAG, "onRespostaConexaoBlueetothPinpad: conexão efetuada com sucesso!");
        ...
        Outras implementações, mostrar para o usuário que a comunicação foi realizada com suceoss, por exemplo.
    }
}