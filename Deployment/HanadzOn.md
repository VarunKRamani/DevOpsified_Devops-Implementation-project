# Project Deployment (HandsON)

**Pre-deployment tests** 
- Docker local image build and access 
- CI workflow checks


<img width="1077" height="593" alt="Screenshot 2026-12-02 142121" src="https://github.com/user-attachments/assets/3aa6ccd3-3c24-46c7-958d-403796988bad" />
<img width="1917" height="555" alt="Screenshot 2026-12-02 125552" src="https://github.com/user-attachments/assets/09f02f50-2912-4b5c-b539-ad61447a98d3" />
<img width="1917" height="860" alt="Screenshot 2026-12-02 125616" src="https://github.com/user-attachments/assets/1e3f4b02-dbf4-416d-9ea4-c8d961174534" />
<img width="1917" height="717" alt="Screenshot 2026-12-02 125647" src="https://github.com/user-attachments/assets/d68bcd99-0d44-4566-9ae4-57933e5f9738" />

Code-quality job issue -- and FIX. 

<img width="1917" height="777" alt="Screenshot 2026-12-02 125804" src="https://github.com/user-attachments/assets/d31c74c3-e2e8-4e62-a784-832f98131e86" />

After fix  -- run 

<img width="1892" height="807" alt="Screenshot 2026-12-02 141502" src="https://github.com/user-attachments/assets/ecf0b51b-6433-4f8c-bac2-3e36c27c9b55" />
<img width="1882" height="812" alt="Screenshot 2026-12-02 141623" src="https://github.com/user-attachments/assets/995170ca-c655-46e7-8b56-573280adb7fc" />
<img width="1895" height="841" alt="Screenshot 2026-12-02 141708" src="https://github.com/user-attachments/assets/cb882480-8347-4857-b787-c1fb160f5ab6" />
<img width="1901" height="691" alt="Screenshot 2026-12-02 152538" src="https://github.com/user-attachments/assets/2870e30a-63c5-4a96-9c01-be85c402eb74" />



**Test 2 - new static commit and CI workflow**

<img width="1163" height="578" alt="Screenshot 2026-12-08 150945" src="https://github.com/user-attachments/assets/ec114e51-b5c7-483e-99ca-f3f5e684c514" />

<img width="1892" height="807" alt="Screenshot 2026-12-08 151044" src="https://github.com/user-attachments/assets/77a5aa40-4abc-4fc1-adaa-e2bb851ba7dc" />


- Prerequisites installation --
<img width="1237" height="347" alt="image" src="https://github.com/user-attachments/assets/e511941a-1d27-4540-b703-d78da4185a1b" />

- AWS Configure --
<img width="880" height="241" alt="image" src="https://github.com/user-attachments/assets/4bd915c6-9e79-4ae6-a75b-6d1ab1454f64" />

- Cluster creation --
Run `eksctl create cluster \
  --name go-web-app-cluster \
  --region us-east-2 \
  --node-type t3.small \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 2`
<img width="1302" height="868" alt="Screenshot 2026-12-13 172914" src="https://github.com/user-attachments/assets/6936847e-e8ed-4908-be93-2f9b298c1a87" />
<img width="1308" height="707" alt="Screenshot 2026-12-13 172930" src="https://github.com/user-attachments/assets/2bc7430e-65bf-4039-84b9-3e78e3aa38f2" />

  
- Nginx installation --
run ` `
<img width="1310" height="582" alt="Screenshot 2026-12-13 173537" src="https://github.com/user-attachments/assets/5e34f2fb-9636-4268-a38b-fbb0f5c26401" />

- Helm chart installation --
run ` `

- CD(ArgoCD) Setup --

- Verification --

- Teardown (AWS resource destruction/deletion) --
