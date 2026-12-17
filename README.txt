Prologue by HTML5 UP
html5up.net | @ajlkn
Free for personal and commercial use under the CCA 3.0 license (html5up.net/license)


This is Prologue, a simple, single page responsive site template. It features a
clean, minimalistic design and a sticky sidebar with navigation-linked scrolling.

Demo content images* are courtesy of the ridiculously talented Felicia Simion. Check out
more of her amazing work over at deviantART:

http://ineedchemicalx.deviantart.com/

(* = Not included! Only meant for use with my own on-site demo, so please do NOT download
and/or use any of Felicia's work without her explicit permission!)

Demo banner images* courtesy of Unsplash, a radtastic collection of CC0 (public domain)
images you can use for pretty much whatever.

(* = Not included)

AJ
aj@lkn.io | @ajlkn

PS: Not sure how to get that contact form working? Give formspree.io a try (it's awesome).


Credits:

	Demo Images:
		Felicia Simion (ineedchemicalx.deviantart.com)
		Unsplash (unsplash.com)

	Icons:
		Font Awesome (fontawesome.io)

	Other
		jQuery (jquery.com)
		Scrollex (github.com/ajlkn/jquery.scrollex)
		Responsive Tools (github.com/ajlkn/responsive-tools)


Docker and GitHub Actions deployment:

The GitHub Actions workflow builds this static site into an Apache HTTP Server
container, pushes the image to Docker Hub, and deploys that image to an Ubuntu
or Debian EC2 instance when code is pushed to the main branch.

Before using the workflow:

1. Create a public Docker Hub repository named apache2-website.
2. In the GitHub repository settings, add these Actions secrets:
   - DOCKERHUB_USERNAME: your Docker Hub username
   - DOCKERHUB_TOKEN: a Docker Hub access token with permission to push images
   - EC2_HOST: the EC2 public DNS name or IP address
   - EC2_USER: the SSH user for the instance (commonly ubuntu)
   - EC2_SSH_KEY: the private SSH key for that user
   - EC2_KNOWN_HOSTS: the verified SSH host-key line(s) for the EC2 host
3. Configure the EC2 security group to allow inbound TCP port 80 and SSH
   (restrict SSH to trusted source IPs). The SSH user must have passwordless
   sudo privileges. The workflow installs Docker if needed and stops a running
   host Apache service so the container can use port 80.

To populate EC2_KNOWN_HOSTS, obtain the host key using ssh-keyscan and verify
its fingerprint against a trusted source before saving the output as a secret.
The deployment pulls the commit-specific image tag and starts it as a
restartable container named apache2-website.