## Deploying an update

Once the updated code lands on the `master` branch, we want to explicitly deploy to production by pushing the changes to the `prod` branch as well. A simple way to do it is running `git push origin master:prod` (just make sure your local `master` branch is up to date).

Pushing to the `prod` branch triggers the deployment workflow that builds the new images and updates the server once they are ready. Pay attention to the workflow run and check if the app responds properly once the changes are deployed. If the app fails to respond, you can also try restarting it by running:

```shell
./bin/server/down.sh
./bin/server/up.sh
```

## Debugging errors

The first step is to try reproducing the error from the UI, we can look at the network tab to see if there are any more details in the error response. To further investigate the error we can SSH into the production instance and look for more information in the logs. For example, if you're observing an 500 Internal Server Error, you can start live filtered log:

```shell
docker-compose logs -f server | grep -C 200 "Sent 500"
```

and then trigger the failing action from the UI, that's the easiest way to get logs about the error in question.