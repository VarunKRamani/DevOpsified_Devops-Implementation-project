# Planned Project Advancements:
_____
## **IAC - Infrastructure As Code:**
Implementing IAC is will the first advancement for this project, for this we are using **OpenTofu**


 Demo with creation of S3 bucket in the reagion us-east-2 and deletion through opentofu. 
 
- Installation of tofu and `s3test.tf` file creation for S3 bucket
<img width="917" height="766" alt="Screenshot 2026-12-22 232830" src="https://github.com/user-attachments/assets/8aed6975-6bd3-4e39-96ba-049c20b6edcd" />

- `tofu inti` 
<img width="892" height="617" alt="Screenshot 2026-12-22 232845" src="https://github.com/user-attachments/assets/c9af8f22-1b80-48c9-b7a2-8991bd2035b0" />

- `tofu plan`
<img width="916" height="746" alt="Screenshot 2026-12-22 232927" src="https://github.com/user-attachments/assets/2fb552a5-d421-48cb-80f2-1014fc29e0da" />
<img width="907" height="747" alt="Screenshot 2026-12-22 233000" src="https://github.com/user-attachments/assets/9323244d-9279-4a28-8697-3b1fc52f8d41" />

- `tofu apply`
<img width="917" height="761" alt="Screenshot 2026-12-22 233106" src="https://github.com/user-attachments/assets/8ac1c3cc-24f1-4979-8139-49d29c289885" />
<img width="917" height="767" alt="Screenshot 2026-12-22 233118" src="https://github.com/user-attachments/assets/5a5656d5-e22d-44f9-8d6c-d85228348c36" />

- verification  `aws s3 ls --bucket-region us-east-2`, bucket named `my-opentofu-demo-bucket-849` is created under the requried region as mentioned `s3test.tf` file.
<img width="907" height="747" alt="Screenshot 2026-12-22 233303" src="https://github.com/user-attachments/assets/d236f5f9-e65b-43a0-82c5-3b44b94b2b93" />

- `tofu destroy` - deletion
<img width="917" height="770" alt="Screenshot 2026-12-22 233407" src="https://github.com/user-attachments/assets/c07a0a2a-38c1-44c3-8a04-e52b1e5f07d7" />
<img width="908" height="762" alt="Screenshot 2026-12-22 233416" src="https://github.com/user-attachments/assets/96c29a98-bb43-41e8-8470-fb4c49b10159" />

- Verifying of deletion of the created s3 bucket.
<img width="916" height="766" alt="Screenshot 2026-12-22 233523" src="https://github.com/user-attachments/assets/89ad8c15-556a-497a-805d-90fcf0518b41" />

### As mention this was a **demo to understand working of Opentofu**, We will implement this for the **EKS cluster** creation for the project 
___________

## Gateway API
___________
## DEVSECOPS
___________
## Observability




