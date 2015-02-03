Create entity class:

```php
<?php
// src/QBH/StoreMediaBundle/Entity/Image.php

namespace QBH\StoreMediaBundle\Entity;

use \Elcodi\Component\Media\Entity\Image as BaseImage;

class Image extends BaseImage
{

}
```

Create the mapping file. It must include all fields, the *old* and the new ones:

```yml
# src/QBH/StoreMediaBundle/Resources/config/doctrine/Image.orm.yml
QBH\StoreMediaBundle\Entity\Image:
    type: entity
    repositoryClass: Elcodi\Component\Media\Repository\ImageRepository
    table: image
    id:
        id:
            type: integer
            generator:
                strategy: AUTO
    fields:
        name:
            column: name
            type: string
            length: 255
            nullable: false
            unique: false
        path:
            column: path
            type: string
            length: 255
            nullable: true
            unique: false
        contentType:
            column: content_type
            type: string
            length: 255
            nullable: false
            unique: false
        extension:
            column: extension
            type: string
            length: 10
            nullable: false
            unique: false
        size:
            column: size
            type: integer
            length: 11
            nullable: false
            unique: false
        width:
            column: width
            type: integer
            length: 11
            nullable: false
            unique: false
        height:
            column: height
            type: integer
            length: 11
            nullable: false
            unique: false
        createdAt:
            column: created_at
            type: datetime
            nullable: true
        updatedAt:
            column: updated_at
            type: datetime
            nullable: true
        enabled:
            column: enabled
            type: boolean

    lifecycleCallbacks:
        preUpdate: [loadUpdateAt]
        prePersist: [loadUpdateAt]
```

Override Elcodi mapping:

```yml
# src/QBH/StoreBundle/Resources/config/mappings.yml
elcodi_media:
    mapping:
        image:
            class: QBH\StoreMediaBundle\Entity\Image
            mapping_file: @StoreMediaBundle/Resources/config/doctrine/Image.orm.yml
```