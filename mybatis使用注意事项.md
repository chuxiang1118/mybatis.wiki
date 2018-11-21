使用generate生成的sql语句，当新增或者更新成功时，会将原先传入的对象变更为变更完成时的数据。如：
private void insertData(final _XXOBJ_ x) {
        XXOBJ obj = new XXOBJ();
        _BeanUtils.copyProperties(x,obj )_;
        try {
            int count = service.queryCount(obj );
            int updateNum = 0;
            if (count > 0) {
                updateNum = service.update(obj );
            } else {
                updateNum = service.add(obj );
            }
        } catch (Exception e) {
        }
    }
//不可直接操作原对象x,update和add操作结束时，会将插入或者更新完成后的对象的id赋值给 obj