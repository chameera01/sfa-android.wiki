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
