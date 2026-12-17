# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T00:52:30.500196+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0049` n `13`; crypto_alt avg `-0.2398` n `240`; crypto_major avg `0.051` n `8`; equity avg `0.0524` n `170`; fx avg `0.0146` n `6`; index avg `0.0028` n `27`; metal avg `-0.0638` n `21`; unknown avg `-0.0466` n `1280`
- 1h: commodity avg `-0.0171` n `13`; crypto_alt avg `-0.125` n `240`; crypto_major avg `0.6283` n `8`; equity avg `-0.0697` n `170`; fx avg `-0.0107` n `6`; index avg `-0.0211` n `27`; metal avg `-0.0387` n `21`; unknown avg `0.3307` n `1254`
- 4h: commodity avg `0.0105` n `13`; crypto_alt avg `0.3798` n `240`; crypto_major avg `1.0491` n `8`; equity avg `0.1454` n `170`; fx avg `-0.0183` n `6`; index avg `-0.0327` n `27`; metal avg `0.0735` n `21`; unknown avg `0.4293` n `1172`
- 24h: commodity avg `0.8182` n `13`; crypto_alt avg `0.3388` n `240`; crypto_major avg `0.3595` n `8`; equity avg `4.3634` n `170`; fx avg `-0.1577` n `6`; index avg `0.4403` n `27`; metal avg `-0.1782` n `21`; unknown avg `2.9547` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0385`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0359`, n `668`, weak_sample_signal
