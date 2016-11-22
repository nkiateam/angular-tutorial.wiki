## Metadata
![](https://angular.io/resources/images/devguide/architecture/metadata.png)
Metadata는 Angular에게 클래스를 어떻게 처리하는지에 대해 알려줍니다.

앞의 Component에서 설명한 `HeroListComponent`에서 우리는 그것이 단지 클래스일뿐이라는 것을 알 수 있습니다. 그 안에는 프레임워크의 증거는 찾아볼 수 없고, 또한 그안에는 Angular처럼 보이는 어떤 것도 없습니다.
사실 `HeroListComponent`는 단지 클래스입니다. 우리가 Angular에게 알려주기 전까지는 컴포넌트가 아닙니다.
우리는 Angular에게 `HeroListComponent`가 컴포넌트라는 것을 알려주기 위해서는 클래스에 Metadata를 붙여 주어야 합니다.
Typescript에서는 Metadata를 decorator를 사용하여 붙여줄 수 있습니다. 아래 예제에서는 HeroListComponent에 대한 metadata를 정의합니다.

```
@Component({
  moduleId: module.id,
  selector:    'hero-list',
  templateUrl: 'hero-list.component.html',
  providers:  [ HeroService ]
})
export class HeroListComponent implements OnInit {
/* . . . */
}

```