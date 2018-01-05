Welcome to the Clases wiki!
<?php

function IngresoArray($Valor){
    $Serie = array();
    array_push($Serie,$Valor);
    //*print_r($pila);//
    };

function SeleecionArray($PosicionInicial,$PosicionFinal){
    for ($i=$PosicionInicial-1 ; $i < $PosicionFinal; $i++) {
        $Resultado = array($Serie[$i]);
        print_r( array_values( $Resultado ));
    }
};
    

for ($i=0; $i=6000; $i++) {
    $i;
    $n1=0; 
    $n2=1; 
    $Valor=$n1+$n2; 
    $n1=$n2; 
    $n2=$Valor; 
    IngresoArray($Valor);
    } 
;
 
echo SeleecionArray(21,42);

}

?>