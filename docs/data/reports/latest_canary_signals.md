# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T16:07:31.743999+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0041` n `13`; crypto_alt avg `0.0854` n `240`; crypto_major avg `0.0094` n `8`; equity avg `-0.0186` n `206`; fx avg `0.0044` n `6`; index avg `0.0001` n `27`; metal avg `0.0177` n `21`; unknown avg `0.0898` n `1331`
- 1h: commodity avg `0.0028` n `13`; crypto_alt avg `0.329` n `240`; crypto_major avg `0.3207` n `8`; equity avg `0.0053` n `206`; fx avg `0.0044` n `6`; index avg `0.0012` n `27`; metal avg `0.0376` n `21`; unknown avg `-0.3544` n `1327`
- 4h: commodity avg `0.0038` n `13`; crypto_alt avg `0.0319` n `240`; crypto_major avg `0.0158` n `8`; equity avg `0.0614` n `206`; fx avg `-0.0118` n `6`; index avg `0.0037` n `27`; metal avg `0.0478` n `21`; unknown avg `4.5052` n `1331`
- 24h: commodity avg `-0.0469` n `13`; crypto_alt avg `0.3436` n `240`; crypto_major avg `0.3375` n `8`; equity avg `0.3839` n `203`; fx avg `-0.043` n `6`; index avg `0.0177` n `27`; metal avg `0.0891` n `21`; unknown avg `160.091` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
