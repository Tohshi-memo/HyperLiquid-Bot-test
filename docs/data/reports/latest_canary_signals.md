# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T09:37:36.036256+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.6935` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0381` n `13`; crypto_alt avg `-0.1437` n `240`; crypto_major avg `-0.3869` n `8`; equity avg `-0.2132` n `188`; fx avg `-0.008` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0311` n `21`; unknown avg `0.7221` n `1296`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `0.3304` n `240`; crypto_major avg `0.1132` n `8`; equity avg `0.1289` n `188`; fx avg `0.0013` n `6`; index avg `-0.0109` n `27`; metal avg `0.0087` n `21`; unknown avg `0.3146` n `1272`
- 4h: commodity avg `0.4852` n `13`; crypto_alt avg `0.9707` n `240`; crypto_major avg `0.9082` n `8`; equity avg `-0.7853` n `188`; fx avg `0.046` n `6`; index avg `-0.0763` n `27`; metal avg `-0.0734` n `21`; unknown avg `0.2214` n `1206`
- 24h: commodity avg `0.8884` n `13`; crypto_alt avg `-1.1754` n `240`; crypto_major avg `-0.9347` n `8`; equity avg `-3.0763` n `187`; fx avg `0.1049` n `6`; index avg `-0.2949` n `27`; metal avg `-0.4142` n `21`; unknown avg `0.4654` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
