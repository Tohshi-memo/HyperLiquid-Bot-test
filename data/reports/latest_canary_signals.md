# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T20:52:33.105921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.0986` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.025` n `13`; crypto_alt avg `0.0399` n `240`; crypto_major avg `0.0492` n `8`; equity avg `-0.0648` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0144` n `21`; unknown avg `2.5565` n `1278`
- 1h: commodity avg `0.0267` n `13`; crypto_alt avg `-0.0447` n `240`; crypto_major avg `-0.1285` n `8`; equity avg `-0.3059` n `169`; fx avg `0.0021` n `6`; index avg `-0.0759` n `27`; metal avg `-0.0845` n `21`; unknown avg `4.9657` n `1254`
- 4h: commodity avg `0.0619` n `13`; crypto_alt avg `0.6472` n `240`; crypto_major avg `1.3075` n `8`; equity avg `-0.7911` n `169`; fx avg `0.0168` n `6`; index avg `-0.1095` n `27`; metal avg `0.0284` n `21`; unknown avg `2.1822` n `1252`
- 24h: commodity avg `-0.386` n `13`; crypto_alt avg `-0.9266` n `240`; crypto_major avg `-0.8254` n `8`; equity avg `-0.734` n `169`; fx avg `0.2499` n `6`; index avg `-0.1999` n `27`; metal avg `0.3882` n `21`; unknown avg `77.2277` n `1123`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
