# Considerations
```bash
# Running a container with volume mounts using windows git-bash
docker run -it -p 40120:40120 -p 30120:30120 -p 30120:30120/udp -v /${PWD}/resources:/opt/cfx-server-data/resources -v /${PWD}/txData:/txData pw/fivem
```