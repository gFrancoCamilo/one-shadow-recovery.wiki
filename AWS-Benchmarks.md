A large part of this tutorial is based on the one from the original [Hotstuff codebase](https://github.com/asonnino/hotstuff/wiki/AWS-Benchmarks).

## Step 1. Set up your AWS credentials

Set up your AWS credentials to enable programmatic access to your account from your local machine. These credentials will authorize your machine to create, delete, and edit instances on your AWS account programmatically. First of all, [find your 'access key id' and 'secret access key'](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-creds). Then, create a file `~/.aws/credentials` with the following content:

```bash
[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
```

Do not specify any AWS region in that file as the python scripts will allow you to handle multiple regions programmatically.

## Step 2. Add your SSH public key to your AWS account

You must now [add your SSH public key to your AWS account](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html). This operation is manual (AWS exposes little APIs to manipulate keys) and needs to be repeated for each AWS region that you plan to use. Upon importing your key, AWS requires you to choose a 'name' for your key; ensure you set the same name on all AWS regions. This SSH key will be used by the python scripts to execute commands and upload/download files to your AWS instances. If you don't have an SSH key, you can create one using [ssh-keygen](https://www.ssh.com/ssh/keygen/):

```bash
ssh-keygen -f ~/.ssh/aws
```

### Step 3. Configure the testbed

The file [settings.json](https://github.com/gFrancoCamilo/one-shadow-recovery/blob/main/benchmark/settings.json) (located in [one-shadow-recovery/benchmarks](https://github.com/gFrancoCamilo/one-shadow-recovery/tree/main/benchmark)) contains all the configuration parameters of the testbed to deploy. Its content looks as follows:

```json
{
    "testbed": "hotstuff",
    "key": {
        "name": "aws",
        "path": "/absolute/key/path"
    },
    "ports": {
        "consensus": 8000,
        "mempool": 7000,
        "front": 6000
    },
    "repo": {
        "name": "one-shadow-recovery",
        "url": "https://github.com/gFrancoCamilo/one-shadow-recovery.git",
        "branch": "main"
    },
    "instances": {
        "type": "m5d.8xlarge",
        "regions": ["us-east-1", "eu-north-1", "ap-southeast-2", "us-west-1", "ap-northeast-1"]
    }
}
```

## Step 4. Create a testbed

The AWS instances are orchestrated with [Fabric](http://www.fabfile.org/) from the file [fabfile.py](https://github.com/gFrancoCamilo/one-shadow-recovery/blob/main/benchmark/fabfile.py) (located in [one-shadow-recovery/benchmarks](https://github.com/gFrancoCamilo/one-shadow-recovery/tree/main/benchmark)); you can list all possible commands as follows:

```bash
cd hotstuff/benchmark
fab --list
```

The command fab create creates new AWS instances; open [fabfile.py](https://github.com/gFrancoCamilo/one-shadow-recovery/blob/main/benchmark/fabfile.py) and locate the create task:

```python
@task
def create(ctx, nodes=2):
    ...
```

The parameter `nodes` determines how many instances to create in each AWS region. That is, if you specified 5 AWS regions as in the example of step 3, setting nodes=2 will creates a total of 10 machines:

```bash
$ fab create

Creating 10 instances |██████████████████████████████| 100.0% 
Waiting for all instances to boot...
Successfully created 10 new instances
```

You can then clone the repo and install rust on the remote instances with fab install:

```bash
$ fab install

Installing rust and cloning the repo...
Initialized testbed of 10 nodes
```

## Step 5: Run a benchmark

After setting up the testbed, running a benchmark on AWS is similar to running it locally. Locate the task remote in [fabfile.py](https://github.com/gFrancoCamilo/one-shadow-recovery/blob/main/benchmark/fabfile.py):

```python
@task
def remotemal(ctx):
    ...
```
The benchmark parameters are similar to local benchmarks but allow to specify the number of nodes and the input rate as arrays to automate multiple benchmarks with a single command; the parameter `runs` specifies the number of times to repeat each benchmark (to later compute the average and stdev of the results):

```python
bench_params = {
    'faults': 0,
    'nodes': [10, 20, 30],
    'rate': [20_000, 30_000, 40_000],
    'tx_size': 512,
    'duration': 300,
    'runs': 2,
}
```
Similarly to local benchmarks, the scripts will deploy as many clients as nodes and divide the input rate equally amongst each client. Each client shares an AWS instance with a node, and only submit transactions to the node with whom they share the machine.

Once you specified both `bench_params` and `node_params as desired, run:

```bash
$ fab remotemal
```
