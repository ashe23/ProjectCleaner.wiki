For better understanding how plugin works, lets first define which assets are unused.

Used asset criterias:
1. Is Primary Asset (Level assets are Primary by default)
1. Is Dependency of primary asset
1. Is indirectly used (in source code or config files)
1. Has external referencers outside "/Game" folder
1. Is excluded asset

1. Primary assets
This are Level assets or user created assets.