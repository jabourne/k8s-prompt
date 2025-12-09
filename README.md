# k8s-prompt
Sets the bash prompt to include the current context, works well with Rancher.

## How to use

* ensure all your kubernetes config files are in seperate files in $HOME/.kube. Each file should reflect the name of the cluster and end in .yaml
* add the contents of bashrc to your .bashrc
* put setcon in your path
* Logout and log back in

To set your context or cluster, run 

    . setcon

It will ask you for the cluster based on the list for ~/.kube/*yaml

Enter the name of the cluster, and you should see your new cluster name in your shell prompt.

Remember, you must SOURCE the setcon script not just run it as it must set the correct environment variables.
