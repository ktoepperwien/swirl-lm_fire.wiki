Before we compile Swirl-LM, we need to install a few dependencies, including Swirl-Dynamics. Please note that not all TensorFlow versions are currently compatible with Swirl-LM and Swirl-Dynamics. A tested working version of Swirl-Dynamics that can be used with Swirl-LM is commit `c53c46b`. The code below downloads and installs this version from GitHub.

```
echo "Cloning swirl dynamics"                                                      
git clone https://github.com/google-research/swirl-dynamics.git                    
                                                                                   
cd swirl-dynamics                                                                  
echo "Changing to commit c53c46b for python compatibility (April 5, 2024)"         
git checkout c53c46b3b721b507d0bcc1155427510005fa10d9                              
pip3 install .                                                                     
cd ~
```

As an alternative, you may pull the Swirl-Dynamics source code from GitHub and change the required Python version in the `pyproject.toml` to `requires-python = ">=3.10"`. Save the file, then compile and build with:

    $ pip3 install .