# Cleanup and Backup

## 1. What does stopping and removing a container remove and keep?

`docker stop` stops the running container, while `docker rm event-ledger` removes the container and its writable layer. The Docker image and named volume remain, preserving the stored records.

## 2. Which command deletes the records?

`docker volume rm event-data` deletes the named volume and its records. Docker refuses to remove the volume if any container, including a stopped container, is still using it.

## 3. Why is a kept volume not a backup?

A named volume preserves data when containers are replaced. However, accidental volume deletion, disk failure or data corruption can still destroy the records. Therefore, a separate backup is necessary.