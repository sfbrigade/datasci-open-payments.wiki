## Dev Environment

Install pyenv virtual env
```
$ brew install pyenv-virtualenv
```

Add the following lines to your `~/.bash_profile` file
```
if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi                                       
 if which pyenv-virtualenv-init > /dev/null; then
     eval "$(pyenv virtualenv-init -)";
fi
```

Install python
```
$ LDFLAGS="-L/usr/local/opt/sqlite/lib -L/usr/local/opt/zlib/lib" CPPFLAGS="-I/usr/local/opt/sqlite/include -I/usr/local/opt/zlib/include" pyenv install -v 3.6.2
```

Create a new virtual environment and activate
```
pyenv virtualenv 3.6.2 datasci-open-payments
pyenv activate datasci-open-payments
```

Install python packages
```
pip install -r requirements.txt
```

```
brew install readline xz
```

Start jupyter notebook server
```
python3 -m jupyter notebook
```
