## 뽑기 기능의 핵심코드 
1. PokemonInfoService
```java
public Optional<PokemonDetail> getRandom() {
    PokemonDetail data = mapper.getRandom();
    convertRawData(data);
    return Optional.ofNullable(data);
}
```
 ```text
 1) getRandom()메서드를 통해 랜덤 포켓몬 데이터를 포켓몬 DB에서 가져옵니다
 2) 가져온 데이터를 Raw형태로 변환 시켜서 Optinal형태로 pokemonDetail객체를 감싸 반환
 ```

2. PokemonMapper
```java
public interface PokemonMapper {
    PokemonDetail getRandom();
}
```
```text
 1) 
 2) 
```
3. ApiController
```java
@GetMapping("/random")
public PokemonDetail random() {
    PokemonDetail data = infoService.getRandom().orElseThrow(PokemonNotFoundException::new);
    return data;
}
```