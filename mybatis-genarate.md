mybatis Example Criteria like 模糊查询
TOrderExample ex = new TOrderExample();
TOrderExample.Criteria ex_ca = ex.createCriteria();

if(StringUtils.isNotBlank(q.getOrderInfo())){
    //通配符%需要手动加上
    ex_ca.andOrderInfoLike("%"+q.getOrderInfo()+"%");    --注意进行模糊查询的时候需要自己拼接%%
}

此处添加一个es模糊查询 ：  --注意也需要自己拼接一个**  进行模糊查询
QueryBuilders.wildcardQuery(EsConstants.OPERATEBY, "*"+bindSearchDto.getOperateBy()+"*"));  
