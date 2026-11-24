# Changelog

## 0.3.0 — 2026-11-24

The register reads and writes, and the bus set-up, are devices-nv's `RegPort` and `wiring_*` functions, and `Lps22Port` is smaller by them.  The release depends on devices-nv 0.4.1.

### Breaking

- **`Lps22Port` has the supertrait `RegPort` and no longer declares `read_regs` and `write_reg`.**  A type that implements `Lps22Port` for a bus of its own moves those two methods, unchanged, into an `impl RegPort`.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyPort
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...

  impl Lps22Port for MyPort
      ...                      // the other methods stay where they are
  ```

  The package's own types are migrated.  A caller that holds one of them is unaffected.

### Deprecated

- `i2c_setup`, `spi_setup`, `irq_level_of`, `reg_read`, `reg_write`: each is a one-line function over the method or the `wiring_*` function that replaces it, warns W1001 at a call with the replacement named, and is removed in the next release.  `Lps22Port` itself is the driver's trait and stays.

### Changed

- The register helpers the module carried (`reg_read`, `reg_write`, `reg_update` over its port) are devices-nv's `RegPort` methods (`read_reg`, `write_reg_verified`, `update_reg_verified` and the others); the module calls them as `p.read_reg(reg)`.
- The bus set-up and the interrupt-level read are devices-nv's `wiring_i2c_setup`, `wiring_spi_setup` and `wiring_irq_level`, called with the part's rate and mode.
- `reg_update` stays a function of the module and is not deprecated: it writes, reads the register back and compares under the mask, which `update_reg_verified` does not do; it calls `read_reg` and `write_reg` of the port.
- Image size on nrf52840-dk, `.text` plus read-only data, before and after: 18,276 bytes before and 18,260 after on the read-out (nrf52-qemu: 8,544 and 8,544).

## 0.2.0 — 2026-11-12

Moves off its stand-ins onto devices-nv 0.4.0 and embedded-hal-nv 0.4.0. The release depends on both.

- `fifo_drain`, `set_threshold` and `threshold_interrupt` on `Lps22` and
  `Lps22Spi` are gone.  `Barometer.baro_fifo_count` and `baro_fifo_read`
  replace the drain, with the pressures as pascals in a `Vec[Pascals; 32]`;
  `baro_set_threshold` replaces the other two, and sets the threshold and the
  PHE and PLE events together, without a latch.  `fifo_take`, `threshold_set`
  and `threshold_irq` stay for the temperatures, the millipascals and the latch.
- `Barometer.baro_set_reference` writes REF_P on the LPS22HB, in counts of
  1/4096 hPa, and answers `false` on the LPS22HH, whose scale is not known.
- `baro_set_threshold` refuses a negative pressure and one past the
  register, where `threshold_set` held it to the register's top.

## 0.1.0

The first release: a driver for ST's LPS22HB and LPS22HH absolute pressure
sensors on an I2C or an SPI bus.

- `Lps22` (I2C) and `Lps22Spi` (SPI), the types a board's device table
  builds, implementing devices-nv's `Barometer`, `Thermometer` and
  `Identifiable`, with their own methods for the sample in millipascals and
  millidegrees, the one-shot conversion, the output data rate, the low-pass
  filter, the FIFO, the pressure threshold and its interrupt, and register
  access.  `begin` takes the register map from WHO_AM_I (0xB1 an LPS22HB,
  0xB3 an LPS22HH); `with_family` names it.
- The register access as functions over `Lps22Port`, a trait that a type
  holding a bus implements, and the framing of each bus as functions over
  `I2cBus` and `SpiBus`.  An SPI read carries no dummy byte.
- The conversions: the 24-bit pressure at 4096 counts a hectopascal and the
  16-bit temperature at 100 counts a degree.
- The one-shot conversion with its ready flag (ONE_SHOT clears itself),
  after reading the two held high bytes so that block data update does not
  leave the next result unloaded.
- The FIFO modes of both parts under names of this package, the two parts'
  different codes, registers and depths, and a drain into two lists.
- The reference pressure (AUTOZERO, AUTORIFP, the signed reference
  register), the one-point-calibration offset, the pressure threshold and
  its interrupt, the interrupt pad's level and stage, and INT_SOURCE.
- Two async forms: `drdy_arm` and `drdy_disarm`, which arm the INT_DRDY pin
  on any `AsyncEdge` source, and `host_of`, which gives the host scheduler's
  `BarometerAsync` and `ThermometerAsync`.
- The suite runs over a double of the part on both buses, as both parts,
  and covers every line of `src/`.

### Known

- Hardware verification: NOT VERIFIED.  No board carries an LPS22HB or an
  LPS22HH.
- The LPS22HH data sheet was not read.  Its facts come from ST's register
  header and Zephyr's driver; the one-shot time, the FIFO depth and the
  rates that allow low-noise mode are marked "not read" in the source.
- The LPS22HB data sheet is DocID027083 Rev 5 (November 2016).  The brief
  names DS10829 for it; the revision that was fetched is the one above.
- Neither data sheet gives the time of a one-shot conversion.  The 14000
  and 6000 microseconds `conversion_us` answers are bounds.
- The data sheet's note asks for IF_ADD_INC = 0 and single-byte reads on
  I2C when BDU is set.  The driver reads bursts with both set, as ST's C
  driver and Zephyr do.
- The three-wire SPI mode, and the LPS22HH's I3C and pull-up bits, are not
  implemented.
- No board's GPIO implements `AsyncEdge`, so `drdy_arm` has no source on a
  board yet.
