
<img width="929" height="252" alt="kondatedb_1 2" src="https://github.com/user-attachments/assets/a7bd93dc-02a0-4a0a-9134-bc090bb95150" />

## ユーザー管理に関して
ユーザーの管理は、Firebaseに任せているため、DB上のユーザーIDはFirebaseにて発行される。  
FirebaseのユーザーIDは、API通信時に含まれるAuthorizationヘッダーのトークン情報をFirebaseで検証することで取得が可能。  

認証は関しては [#50](https://github.com/dig-9-team-h2mk/kondate-app/issues/50) を参照してください。