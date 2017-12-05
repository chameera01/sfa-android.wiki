# SFA Developer Documentation
### [Home](https://github.com/chameera01/sfa-android/wiki/sfa)
### Upload Data
#### call UploadTables class (ManualSync.java) <br/> 
````java

ivCustomerSync.setOnClickListener(new View.OnClickListener() { 
            @Override
            public void onClick(View view) {
               `UploadTables uplwd = new UploadTables(ManualSync.this);
                ArrayList<String> cusArr =  uplwd.mstCustomerMaster(); //get data from database
                for (final String url : cusArr) {
                     new UploadWithCallback(){  // upload asynctask clss
                     .....
                     }.excute();

                }
}
}
````


### Download 
````java
 //download customer master data
                try {
                    JsonObjGenerate jObjGen = new JsonObjGenerate("url",ManualSync.this);//create JSONObject
                    jObjGen.setFilterType("Customer");//identyfy object by using type to read data when insert to db

                    SyncReturn io = new SyncReturn();
                    io.execute(jObjGen);

                }catch (Exception e){
                   // e.printStackTrace();
                    Toast.makeText(ManualSync.this,"clck.ExceptionCalled",Toast.LENGTH_LONG).show();
                }

````
##### callback listener for download data
````java 
 @Override
    public void receiveData(String result,String filter) {
        Toast.makeText(this, "came inside recieve data", Toast.LENGTH_LONG).show();
        if(result!=null){
            String josnString=result;
            Toast.makeText(this, "result:" + josnString, Toast.LENGTH_LONG).show();
            try{
                JsonFilter_Send josnFilter= new JsonFilter_Send(ManualSync.this.getApplicationContext());
                josnFilter.filterJsonData(josnString,filter);

            }catch (Exception e) {
                Toast.makeText(this,"RecieveData:"+ e.getMessage(),Toast.LENGTH_LONG ).show();
            }
        }else{
            Toast.makeText(this,"is nulllll",Toast.LENGTH_LONG ).show();
        }
        Toast.makeText(ManualSync.this,"method_complete",Toast.LENGTH_LONG).show();
    }
````
