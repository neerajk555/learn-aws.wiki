

## Overview
This lab guide will walk you through creating a free-tier EC2 instance on AWS and connecting to it via SSH from an Ubuntu machine.

**Duration:** 30-45 minutes  
**Cost:** Free (using AWS Free Tier)

## Prerequisites

- AWS Account (with Free Tier eligibility)
- Ubuntu machine (local or VM) with terminal access
- Basic knowledge of Linux commands

## Part 1: Create EC2 Instance on AWS Console

### Step 1: Log into AWS Console

1. Navigate to [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
2. Sign in with your AWS account credentials
3. Ensure you're in your preferred AWS region (check top-right corner)

### Step 2: Navigate to EC2 Dashboard

1. In the AWS Management Console search bar, type **EC2**
2. Click on **EC2** (Virtual Servers in the Cloud)
3. Click the **Launch Instance** button

### Step 3: Configure Instance Details

#### Name and Tags
- **Name:** Enter a name for your instance (e.g., `my-first-ec2-instance`)

#### Application and OS Images (Amazon Machine Image)
1. Select **Amazon Linux 2023 AMI** or **Ubuntu Server 22.04 LTS**
2. Ensure it shows **Free tier eligible** badge
3. Keep Architecture as **64-bit (x86)**

#### Instance Type
1. Select **t2.micro** (Free tier eligible)
   - 1 vCPU
   - 1 GB Memory
   - This is the only free-tier eligible instance type

#### Key Pair (Login)
1. Click **Create new key pair**
2. Enter Key pair name: `my-ec2-keypair` (or your preferred name)
3. Key pair type: **RSA**
4. Private key file format: **.pem** (for use with OpenSSH)
5. Click **Create key pair**
6. **Important:** The `.pem` file will automatically download - save it securely!

#### Network Settings
1. Click **Edit** if not already expanded
2. Keep default VPC
3. Auto-assign public IP: **Enable**
4. Firewall (security groups):
   - Select **Create security group**
   - Security group name: `my-ec2-sg`
   - Description: `Security group for SSH access`
   - Add rule:
     - Type: **SSH**
     - Protocol: **TCP**
     - Port: **22**
     - Source type: **My IP** (recommended for security)
     - Description: `SSH from my IP`

#### Configure Storage
1. Keep default: **8 GiB gp3** (Free tier eligible up to 30 GB)
2. No changes needed

#### Advanced Details
- Leave all as default for this lab

### Step 4: Launch Instance

1. Review your configuration in the **Summary** panel on the right
2. Click **Launch instance**
3. Wait for the success message
4. Click **View all instances** to see your instance

### Step 5: Verify Instance is Running

1. In the EC2 Dashboard, select **Instances** from the left menu
2. Find your instance in the list
3. Wait until **Instance state** shows **Running** (may take 1-2 minutes)
4. Wait until **Status check** shows **2/2 checks passed**
5. Note down the **Public IPv4 address** (e.g., `54.123.45.67`)

## Part 2: Connect to EC2 Instance from Ubuntu

### Step 6: Transfer Key Pair to Ubuntu Machine

If your `.pem` file was downloaded on a different machine, transfer it to your Ubuntu machine:

```bash
# Example using scp (if applicable)
scp /path/to/my-ec2-keypair.pem user@ubuntu-machine:/home/user/

# Or use USB drive, cloud storage, etc.
```

### Step 7: Set Correct Permissions for Key Pair

1. Open terminal on your Ubuntu machine
2. Navigate to where you saved the `.pem` file:
   ```bash
   cd ~/Downloads  # or wherever you saved the file
   ```

3. Set the correct permissions (required for SSH):
   ```bash
   chmod 400 my-ec2-keypair.pem
   ```

4. Verify permissions:
   ```bash
   ls -l my-ec2-keypair.pem
   ```
   Should show: `-r-------- 1 user user`

### Step 8: Connect via SSH

1. Use the SSH command to connect to your EC2 instance:

   **For Amazon Linux 2023 AMI:**
   ```bash
   ssh -i my-ec2-keypair.pem ec2-user@<YOUR-EC2-PUBLIC-IP>
   ```

   **For Ubuntu Server:**
   ```bash
   ssh -i my-ec2-keypair.pem ubuntu@<YOUR-EC2-PUBLIC-IP>
   ```

   Replace `<YOUR-EC2-PUBLIC-IP>` with your actual instance public IP address.

2. If prompted with "Are you sure you want to continue connecting?", type **yes**

3. You should now be connected to your EC2 instance!

### Step 9: Verify Connection

Once connected, verify you're on the EC2 instance:

```bash
# Check hostname
hostname

# Check OS information
cat /etc/os-release

# Check current user
whoami

# Check public IP from inside the instance
curl ifconfig.me
```

### Step 10: Basic Instance Exploration

Try some basic commands:

```bash
# Update package manager
sudo yum update -y    # For Amazon Linux
# OR
sudo apt update       # For Ubuntu

# Check disk space
df -h

# Check memory
free -h

# Check running processes
top
# Press 'q' to quit

# Create a test file
echo "Hello from EC2!" > test.txt
cat test.txt
```

### Step 11: Disconnect from EC2 Instance

```bash
exit
```

You'll return to your Ubuntu machine's terminal.

## Part 3: Reconnecting and Key Storage Best Practices

### Reconnecting to Your Instance

You can reconnect anytime using the same SSH command:

```bash
ssh -i /path/to/my-ec2-keypair.pem ec2-user@<YOUR-EC2-PUBLIC-IP>
```

### Best Practices for Key Storage

1. **Move key to .ssh directory:**
   ```bash
   mkdir -p ~/.ssh
   mv my-ec2-keypair.pem ~/.ssh/
   chmod 400 ~/.ssh/my-ec2-keypair.pem
   ```

2. **Create SSH config for easier access:**
   ```bash
   nano ~/.ssh/config
   ```

   Add the following:
   ```
   Host my-ec2
       HostName <YOUR-EC2-PUBLIC-IP>
       User ec2-user
       IdentityFile ~/.ssh/my-ec2-keypair.pem
   ```

   Save and exit (Ctrl+X, then Y, then Enter)

3. **Now you can connect simply with:**
   ```bash
   ssh my-ec2
   ```

## Troubleshooting

### Issue: "Permission denied (publickey)"
- **Solution:** Check that permissions on `.pem` file are correct (`chmod 400`)
- Verify you're using the correct username (`ec2-user` for Amazon Linux, `ubuntu` for Ubuntu)

### Issue: "Connection timed out"
- **Solution:** Check security group allows SSH (port 22) from your IP
- Verify instance is running
- Check if your IP has changed (update security group if needed)

### Issue: "WARNING: UNPROTECTED PRIVATE KEY FILE"
- **Solution:** The `.pem` file has incorrect permissions. Run `chmod 400 my-ec2-keypair.pem`

### Issue: Can't find public IP
- **Solution:** Go to EC2 Console → Instances → Select your instance → Look for "Public IPv4 address" in the details

## Cleanup (Important!)

When you're done with the lab, **terminate your instance** to avoid charges:

1. Go to EC2 Console
2. Select your instance
3. Click **Instance state** → **Terminate instance**
4. Confirm termination

**Note:** Free tier includes 750 hours/month of t2.micro. If you leave it running all month, you're still within free tier, but it's good practice to terminate when not in use.

## Next Steps

- Explore AWS CLI to manage EC2 instances from command line
- Learn about Elastic IPs (static IPs for your instances)
- Set up a web server (Apache/Nginx) on your EC2 instance
- Configure additional security group rules
- Explore other AWS services (S3, RDS, etc.)

## Additional Resources

- [AWS EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [AWS Free Tier Details](https://aws.amazon.com/free/)
- [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [SSH Key Management Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)

---

**Congratulations!** You've successfully created an EC2 instance and connected to it via SSH from Ubuntu. 🎉
