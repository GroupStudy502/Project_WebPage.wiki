뽑기 기능의 핵심코드 
1. PokemonInfoService
```java
public Optional<PokemonDetail> getRandom() {
    PokemonDetail data = mapper.getRandom();
    convertRawData(data);
    return Optional.ofNullable(data);
}
```
2. PokemonMapper
```java
public interface PokemonMapper {
    PokemonDetail getRandom();
}
```
3. ApiController
```java
@GetMapping("/random")
public PokemonDetail random() {
    PokemonDetail data = infoService.getRandom().orElseThrow(PokemonNotFoundException::new);
    return data;
}
```