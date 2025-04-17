Modern controllers routes need to be added both as `annotation` and in the `config/routes.yml` file

[https://devdocs.prestashop-project.org/8/modules/concepts/controllers/admin-controllers/tabs/](https://devdocs.prestashop-project.org/8/modules/concepts/controllers/admin-controllers/tabs/)

As from `1.7.7`. The `tabs[]` property can be used in the module's constructor:
```
        $tabNames = [];
        foreach (Language::getLanguages(true) as $lang) {
            $tabNames[$lang['locale']] = "Rushdi Module";
        }
        $this->tabs = [
            [
                'route_name' => 'my_module_admin_configure',
                'class_name' => 'AdminMyModule',
                'visible' => true,
                'name' => $tabNames,
                'parent_class_name' => 'AdminParentThemes',
            ],
        ];
```