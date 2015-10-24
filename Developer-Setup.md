#Developer Setup

## Setup Environment

### Install RVM and Ruby
```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
rvm install 2.2.2
rvm use 2.2.2
```

### Install bundler
```
gem install bundler
```

### Install PostgreSQL and Setup database user
[See detailed PostgreSQL installation guide here.](https://wiki.postgresql.org/wiki/Detailed_installation_guides)

```
sudo -u <postgres || whoami> createuser -s -P vitalo
vitalo # set vitalo as the password
```

### Setup Redis
```
brew install redis
redis-server
```

## Setup application

```
git clone https://github.com/khanh2907/vitalo
cd vitalo
bundle install
rails s
```
You should be able to see the application up and running at [http://localhost:3000](http://localhost:3000).

## Testing the application
There unit and integration tests that can be found in the `./spec` directory.

```
rspec
rspec ./spec/features/users/sign_in.spec # to test a specific file
rspec ./spec/features/users/sign_in.spec:15 # to test a specific test case
```

That's all folks!