<?php
$a = array(4,5,11,22,32,44,55,56,66,77,88,99);
$search=33;
$len = count($a);
function binary_search($arr,$s,$begin,$end){
  $mid = floor(($begin+$end)/2);
  $mid_value = $arr[$mid];
    if($mid_value==$s){
        return true;
    }
    else if($mid_value>$s){
        if($begin>$mid-1){
            return false;
        }
        $res= binary_search($arr,$s,$begin,$mid-1);
    }
    else{
        if ($mid+1>$end){ return false;}
        $res =binary_search($arr,$s,$mid+1,$end);
    }
    return $res;
}
$v1 = binary_search($a,$search,0,$len-1 );
echo "结果为:";var_dump($v1);