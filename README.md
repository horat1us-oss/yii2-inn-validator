# Yii2 Validation (UA)

[![Latest Stable Version](https://poser.pugx.org/horat1us/yii2-inn-validator/version)](https://packagist.org/packages/horat1us/yii2-inn-validator)
[![Total Downloads](https://poser.pugx.org/horat1us/yii2-inn-validator/downloads)](https://packagist.org/packages/horat1us/yii2-inn-validator)
[![Test & Lint](https://github.com/horat1us-oss/yii2-inn-validator/actions/workflows/php.yml/badge.svg?branch=master)](https://github.com/horat1us-oss/yii2-inn-validator/actions/workflows/php.yml)
[![codecov](https://codecov.io/gh/horat1us-oss/yii2-inn-validator/branch/master/graph/badge.svg)](https://codecov.io/gh/horat1us-oss/yii2-inn-validator)
[![License](https://poser.pugx.org/horat1us/yii2-inn-validator/license)](https://packagist.org/packages/horat1us/yii2-inn-validator)

## Installation
```bash
composer require horat1us/yii2-inn-validator
```

## InnValidator
Uses [horat1us/inn-parser](https://github.com/horat1us-oss/inn-parser)

```php
<?php

use Horat1us\Inn\Yii\InnValidator;
use Horat1us\Inn;
use yii\base;

$validator = new Inn\Yii\Validator([
    'minAge' => 18,
    'maxAge' => 70,
    'enableCheckSum' => true,
]);
$validator->validate('3184710691');

$model = new class extends base\Model {
    public string $inn;
    public function rules(): array {
        return [
            [['inn',], 'required',],
            [['inn',], InnValidator::class,],
        ];
    }
};
$model->inn = 3184710691;
$model->validate();
```

## License
[MIT](./LICENSE)
