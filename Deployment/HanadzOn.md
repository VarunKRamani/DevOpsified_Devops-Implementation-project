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
<img width="961" height="245" alt="Screenshot 2026-12-13 173629" src="https://github.com/user-attachments/assets/f47a4da3-9425-46da-98e7-eb6de5a721ae" />
<img width="1531" height="832" alt="Screenshot 2026-12-13 173906" src="https://github.com/user-attachments/assets/e6cc2343-9b40-454b-9d4e-0336d7f388a7" />

- Helm chart installation --
run `helm install go-web-app ./go-web-app-chart`
<img width="1530" height="488" alt="Screenshot 2026-12-13 174404" src="https://github.com/user-attachments/assets/4acb814d-4de5-4ef8-b641-c5fe49657c78" />
<img width="1456" height="451" alt="Screenshot 2026-12-13 175902" src="https://github.com/user-attachments/assets/a06e9a2b-a970-4534-b58e-79a956a569cd" />

- CD(ArgoCD) Setup -- Create namespace argocd, insatall ArgoCD and login to the application 
<img width="1137" height="683" alt="Screenshot 2026-12-13 181648" src="https://github.com/user-attachments/assets/e365c117-c5ec-415b-aaf3-fd06dfa955bd" />
<img width="1141" height="680" alt="Screenshot 2026-12-13 181701" src="https://github.com/user-attachments/assets/3f38bfb4-0862-4d6e-8157-66a84d3e3004" />
<img width="1137" height="692" alt="Screenshot 2026-12-13 181759" src="https://github.com/user-attachments/assets/17248d35-c2d2-42ef-b9c0-961495204912" />
<img width="1311" height="695" alt="Screenshot 2026-12-13 181945" src="https://github.com/user-attachments/assets/cdbeaf77-51ea-4637-ab10-b6f70372889e" />
<img width="1592" height="621" alt="Screenshot 2026-12-13 192844" src="https://github.com/user-attachments/assets/6079cde5-93aa-47ac-9183-d752bd2ea72f" />
<img width="1910" height="895" alt="Screenshot 2026-12-13 192512" src="https://github.com/user-attachments/assets/64297ea8-c257-4776-811a-e961eed3c80e" />
<img width="1917" height="847" alt="Screenshot 2026-12-13 192852" src="https://github.com/user-attachments/assets/3e1b1bed-68f5-47b3-b822-f56d3dbe9ce8" />
<img width="1462" height="405" alt="Screenshot 2026-12-13 193130" src="https://github.com/user-attachments/assets/f180bb09-2f20-4d71-979d-5ea27745aafd" />
<img width="1485" height="792" alt="Screenshot 2026-12-13 193146" src="https://github.com/user-attachments/assets/60cf8794-69d5-42e7-8e82-df2133a2177c" />
App Created - New app, set up the application with needed info (name, repo url, branch etc)
<img width="550" height="491" alt="Screenshot 2026-12-13 193302" src="https://github.com/user-attachments/assets/ad65e637-f867-43cf-b7be-5ed936f330e5" />
<img width="1917" height="896" alt="Screenshot 2026-12-13 193311" src="https://github.com/user-attachments/assets/f915b4de-5f8d-4768-9cf2-de16a3a49126" />
<img width="1917" height="912" alt="Screenshot 2026-12-13 193333" src="https://github.com/user-attachments/assets/40ec2dea-20d1-4f38-93fc-da51a9f42a6b" />
<img width="1917" height="1013" alt="Screenshot 2026-12-13 194102" src="https://github.com/user-attachments/assets/fb13d93d-2feb-43ec-b105-a47745e50ca4" />

- Verification -- Browsing the application once deployment is complete 
<img width="1457" height="452" alt="Screenshot 2026-12-13 180146" src="https://github.com/user-attachments/assets/2e62d083-bd7f-46d2-8f1c-23eeb7d35ac2" />
<img width="877" height="290" alt="Screenshot 2026-12-13 180535" src="https://github.com/user-attachments/assets/08fa7159-cb86-4cdd-9663-9da27b2c6b10" />
<img width="1378" height="421" alt="Screenshot 2026-12-13 180806" src="https://github.com/user-attachments/assets/bee6e845-a615-49f5-9240-f3f005dc5ccf" />
<img width="1917" height="882" alt="Screenshot 2026-12-13 193346" src="https://github.com/user-attachments/assets/2c09663c-432e-4dbd-86e0-b40449a1a2eb" />
<img width="1432" height="637" alt="Screenshot 2026-12-13 194043" src="https://github.com/user-attachments/assets/93263e4a-36c3-424c-bbf0-75f9fa1a7aca" />
A change that is pushed --
<img width="822" height="590" alt="Screenshot 2026-12-13 194756" src="https://github.com/user-attachments/assets/b7882298-0613-4dcf-9e17-4ddfd532a60b" />
CI workflow running --
<img width="1905" height="962" alt="Screenshot 2026-12-13 194829" src="https://github.com/user-attachments/assets/cb8d951f-74f4-463b-99d2-9180eab5a8ab" />
<img width="1917" height="885" alt="Screenshot 2026-12-13 194928" src="https://github.com/user-attachments/assets/6b13b0f1-5699-43a3-8a36-d32fdf885331" />

<img width="1906" height="997" alt="Screenshot 2026-12-13 194841" src="https://github.com/user-attachments/assets/0e3110a3-fcea-480f-aae5-03a2ec7da436" />
new image pushed to docker hub --
<img width="920" height="291" alt="Screenshot 2026-12-13 194904" src="https://github.com/user-attachments/assets/4d6cc6a9-1843-477f-b54c-5bb2ffa73f3e" />
CD deployment after the new image pushed and picking up from the values.yaml --
<img width="1917" height="875" alt="Screenshot 2026-12-13 194947" src="https://github.com/user-attachments/assets/0b6ce5a7-ca64-459b-9ac4-04acebcd59c7" />
<img width="1912" height="895" alt="Screenshot 2026-12-13 195119" src="https://github.com/user-attachments/assets/487bbe66-9ca7-4081-ae0d-34c87b0a145c" />
Change Verified with proper CI/CD Integration --
<img width="1910" height="872" alt="Screenshot 2026-12-13 195210" src="https://github.com/user-attachments/assets/eedc1f90-2b07-454a-89c9-f33c22ddc4f8" />

- Teardown (AWS resource destruction/deletion) -- Uninstalling the helm cherts to stop the deployment, deletion of the EKS cluster and verifying from ui/cli `aws eks list-clusters --region us-east-2` for it to return `[]`.
