Welcome to the pycupid wiki!

To create Manylinux container

`sudo docker run -td --name manylinux64 quay.io/pypa/manylinux1_x86_64 bash`

Enter container
`sudo docker exec -it manylinux64 bash`

Install Pre-requisites
`yum groupinstall -y "Development Tools"`
`yum install -y csh libXext-devel libXau-devel libX11-devel libXt-devel libxml2-devel ncurses-devel texlive-multirow python-devel Cython`

Clone git
`git clone https://github.com/ChileanVirtualObservatory/pycupid.git`
`cd pycupid`

Compile
`make -j 4 &> make.log`
