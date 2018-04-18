# Quickstart

This is a version of [Quickstart](https://gohugo.io/getting-started/quick-start/) from the Hugo documentation based on this image.

## Step 1: Install hugo

Not really necessary as docker will do this but the following command will install the latest version of the image:

    docker pull area51/hugo

**Note:** This is the same if you are on amd64 or arm64 - the latest tag is a multiarch image so docker will download the correct layers for your platform.

### Step 1.1: convenience script

To save time you can create a script to run hugo. Create a new file called hugo.sh with the following content:

    #!/bin/sh
    docker run -i --rm -v $(pwd):/work -u $(id -u) -p 1313:1313 area51/hugo hugo $@

Then mark it as executable with `chmod +x hugo.sh` and place it in your search path.

The following commands will refer to this script rather than the full docker command but if you don't create this script then you need to replace hugo.sh with the line above up to but not including the `$@` part.

## Step 2: Create a New Site

    hugo.sh new site quickstart

The above will create a new Hugo site in a folder named `quickstart`

## Step 3: Add a Theme

See themes.gohugo.io for a list of themes to consider. This quickstart uses the beautiful Ananke theme.

    cd quickstart;\
    git init;\
    git submodule add https://github.com/budparr/gohugo-theme-ananke.git themes/ananke;\
    
    # Edit your config.toml configuration file
    # and add the Ananke theme.
    echo 'theme = "ananke"' >> config.toml

## Step 4: Add Some Content

    hugo.sh new posts/my-first-post.md

Edit the newly created content file if you want. Now, start the Hugo server with drafts enabled:

    hugo.sh server -D --bind 0.0.0.0
    
                       | EN  
    +------------------+----+
      Pages            | 10  
      Paginator pages  |  0  
      Non-page files   |  0  
      Static files     |  3  
      Processed images |  0  
      Aliases          |  1  
      Sitemaps         |  1  
      Cleaned          |  0  
    
    Total in 37 ms
    Watching for changes in /work/{content,data,layouts,static,themes}
    Watching for config changes in /work/config.toml
    Serving pages from memory
    Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
    Web Server is available at http://localhost:1313/ (bind address 0.0.0.0)
    Press Ctrl+C to stop

Now open the browser at [http://localhost:1313/](http://localhost:1313/)

**Note:** This differs from the original quickstart as we need to include `--bind 0.0.0.0` otherwise hugo listens to the container's localhost which is inaccessible.
