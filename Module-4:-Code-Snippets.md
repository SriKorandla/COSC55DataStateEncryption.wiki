
## Commands used to mount drive: 
** List the volumes** 
```sh
lsblk
```
**Format the Volume**:

```sh
sudo mkfs -t ext4 /dev/xvdb
```

**Create a Mount Point and Mount**

```sh
sudo mkdir /mnt/mydata
sudo mount /dev/xvdf /mnt/mydata
```

**Verify the Mount:**

```sh
df -h
```

## CloudWatch Commands: 

**Installation** 

```sh
sudo yum install -y amazon-cloudwatch-agent
```

**Configure and Start Service**

```sh
sudo amazon-cloudwatch-agent-config-wizard
sudo systemctl start amazon-cloudwatch-agent

```

## Lambda function code:

```python
import json
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    rekognition = boto3.client('rekognition')
    
    # Get the bucket name and object key from the event
    bucket_name = event['Records'][0]['s3']['bucket']['name']
    object_key = event['Records'][0]['s3']['object']['key']
    
    # Call Rekognition to detect faces in the image
    response = rekognition.detect_faces(
        Image={
            'S3Object': {
                'Bucket': bucket_name,
                'Name': object_key
            }
        },
        Attributes=['ALL']
    )
    
    # Determine if any faces were detected
    face_detected = len(response['FaceDetails']) > 0
    
    # Tag the image in S3 based on the presence of a face
    tag_value = 'Face' if face_detected else 'No Face'
    
    s3.put_object_tagging(
        Bucket=bucket_name,
        Key=object_key,
        Tagging={
            'TagSet': [
                {
                    'Key': 'FaceDetection',
                    'Value': tag_value
                }
            ]
        }
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps(f'Image tagged with {tag_value}')
    }
```