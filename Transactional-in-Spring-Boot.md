To make your `WasteBinService` class transactional, you can use the `@Transactional` annotation from Spring. This annotation can be applied at the class level or method level. Here's how you can modify your `WasteBinService` class to include transactions:

1. Add the `@Transactional` annotation to the class to make all methods transactional.
2. Add the `@Transactional` annotation to specific methods if you only want those methods to be transactional.

Here's the updated `WasteBinService` class with transactions:

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional
public class WasteBinService {

    private WasteBinRepository wasteBinRepository;

    @Autowired
    public WasteBinService(WasteBinRepository wasteBinRepository) {
        this.wasteBinRepository = wasteBinRepository;
    }

    @Transactional(readOnly = true)
    public WasteBinDTO getWasteBinByLocation(String location) {
        return WasteBinMapper.toDTO(wasteBinRepository.findByLocation(location));
    }

    @Transactional(readOnly = true)
    public List<WasteBinDTO> getWasteBinsByLocationCustom(String location) {
        return WasteBinMapper.toDTOs(wasteBinRepository.getByLocationNative(location));
    }

    @Transactional(readOnly = true)
    public List<WasteBinDTO> getWasteBinByLatitude(double latitude) {
        List<WasteBin> wasteBins = wasteBinRepository.findByLatitude(latitude);
        List<WasteBinDTO> wasteBinDTOs = WasteBinMapper.toDTOs(wasteBins);
        return wasteBinDTOs;
    }

    @Transactional(readOnly = true)
    public WasteBinDTO getWasteBinByLongitude(double longitude) {
        WasteBin wasteBin = wasteBinRepository.findByLongitude(longitude);
        WasteBinDTO wasteBinDTO = WasteBinMapper.toDTO(wasteBin);
        return wasteBinDTO;
    }

    @Transactional
    public WasteBinDTO createWasteBin(WasteBinDTO wasteBinDTO) {
        WasteBin wasteBin = WasteBinMapper.toEntity(wasteBinDTO);
        wasteBin = wasteBinRepository.save(wasteBin);
        return WasteBinMapper.toDTO(wasteBin);
    }

    @Transactional(readOnly = true)
    public List<WasteBinDTO> getWasteBins() {
        return WasteBinMapper.toDTOs(wasteBinRepository.findAll());
    }
}
```

### Explanation:

1. **Class-Level `@Transactional`:**
   - Applying `@Transactional` at the class level makes all methods in the class transactional by default.
   - Methods marked with `@Transactional(readOnly = true)` are read-only and do not modify data, optimizing transaction management for read operations.

2. **Method-Level `@Transactional`:**
   - The `createWasteBin` method is marked with `@Transactional` to indicate that it modifies data and should be executed within a transaction.
   - Methods like `getWasteBinByLocation`, `getWasteBinsByLocationCustom`, `getWasteBinByLatitude`, `getWasteBinByLongitude`, and `getWasteBins` are marked with `@Transactional(readOnly = true)` to indicate they are read-only operations, optimizing performance for these methods.