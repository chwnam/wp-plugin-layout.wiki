WPPL에서 옵션을 다루는 법을 제안합니다.


## 오브젝트 클래스
`includes/objects` 디렉토리 하에 `class-wppl-option.php` 파일, WPPL_Option 클래스를 작성합니다.

## 핸들러 클래스
`includes/handlers` 디렉토리 하에 `class-wppl-object-handler.php` 파일, WPPL_Option_Handler 클래스를 작성합니다.

### 핸들러의 register_setting() 대행
핸들러는 WPPL_Meta_Handler와 유사하게 코드 동작할 것입니다.

```php
// class WPPL_Option_Handler implements WPPL_Module, WPPL_Object_Handler
public function get_objects() : array {
    $objects = [
        new WPPL_Option( 'option_group', 'option_name', [ 'type' => 'page', 'group' => '', .... ], 'alias' )
    ];
    return apply_filters( 'wppl_option_objects', $objects );
}
```

### 핸들러에서 WPPL_Meta() 클래스 획득
WPPL_Option 생성자의 마지막 파라미터는 앨리어스(alias)로, 핸들러에서 쉽게 WPPL_Option 클래스로 접근하도록 하게 합니다. 이를 통해, 다음처럼 옵션 클래스를 획득할 수 있겠습니다.

```php
$foo = wppl()->handler->option->foo;
$option_value = $foo->get();
```

옵션 핸들러에서 존재하지 않는 앨리어스에 접근할 때는 BadMethodCallException() 이 발생합니다. option->foo는 매직 메서드 __get()에 의해 생성됩니다.
