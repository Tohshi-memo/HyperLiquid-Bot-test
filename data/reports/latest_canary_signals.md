# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T23:52:30.828602+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `0.2966` n `240`; crypto_major avg `0.2716` n `8`; equity avg `0.0684` n `170`; fx avg `-0.0067` n `6`; index avg `0.0014` n `27`; metal avg `-0.0051` n `21`; unknown avg `0.0723` n `1280`
- 1h: commodity avg `-0.0214` n `13`; crypto_alt avg `0.4729` n `240`; crypto_major avg `0.3167` n `8`; equity avg `0.0451` n `170`; fx avg `-0.0217` n `6`; index avg `-0.0306` n `27`; metal avg `0.1046` n `21`; unknown avg `0.4742` n `1240`
- 4h: commodity avg `0.0854` n `13`; crypto_alt avg `0.8868` n `240`; crypto_major avg `0.5929` n `8`; equity avg `0.7795` n `170`; fx avg `0.001` n `6`; index avg `0.0464` n `27`; metal avg `0.2191` n `21`; unknown avg `0.6137` n `1172`
- 24h: commodity avg `0.9302` n `13`; crypto_alt avg `0.6433` n `240`; crypto_major avg `-0.3672` n `8`; equity avg `4.2324` n `170`; fx avg `-0.0266` n `6`; index avg `0.446` n `27`; metal avg `-0.0849` n `21`; unknown avg `2.5186` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0489`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0431`, n `668`, weak_sample_signal
