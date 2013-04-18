Running Purpose Platform using [Vagrant](http://vagrantup.com) gives a consistent development environment independent of operating system details. It's a quick and simple way to get Platform running.

To use:
- Install [VirtualBox](http://virtualbox.org) and [vagrant](http://vagrantup.com). 
- In the directory you've cloned Platform run
  - `vagrant up`  (...wait while stuff happens...)
  - `vagrant ssh`
  - `cd /platform`
  - `foreman start -f Platform.dev`
- Visit `localhost:5000` in your web browser.

If you want custom configuration in your `.env`, create a file called `env.local` with that configuration. It will be merged into the default configuration.

## Troubleshooting

Sometimes the gem / bundler steps fail to run. If this happens just
run them manually. The trace will tell you which line failed. In
most cases this will do:

    vagrant ssh
    cd /platform
    bundle

## Details
This setup installs all dependencies and then shares the current
directory (containing the Platform code) on the host as /platform on
the guest VM. Thus you can edit code as normal and changes will be
instantly available to the VM. It also forward port 5000 from the
guest to the host, so you can view pages in your usual web browser.

Note there is no security etc. so this environment is not suitable for deployment.

The environment is intended to Heroku-esque, but I haven't made any effort to exactly mirror the setup on Heroku.

