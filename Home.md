# Installation and Environment Setup

### Install PHP and Composer
#### Linux
`sudo apt-get update`    
`sudo apt-get install php5 git php5-curl`


#### OSX
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null`    
`brew install curl` 
   
Navigate to your project root   
`curl -sS https://getcomposer.org/installer | php`  
`composer update`

### Install Oil
`$ curl get.fuelphp.com/oil | sh  `

### Initialize
`oil create codestr`    
`cd codestr/`    
`rm -fr .git`    
`git init`    
`git remote add origin https://github.com/Codestr/codestr-fuel.git`    
`git fetch`    
`git reset --hard origin/develop`    
