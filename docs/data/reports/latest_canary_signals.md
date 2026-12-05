# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T19:07:24.798860+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.2` - Polymarket crypto volume is unusually high.
- 1h_commodity_crypto_divergence: score `-2.0821` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-2.0785` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.0618` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_equity_divergence: score `-1.623` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.01` n `13`; crypto_alt avg `-0.3188` n `240`; crypto_major avg `-0.4893` n `8`; equity avg `-0.0996` n `169`; fx avg `-0.0001` n `6`; index avg `-0.0037` n `27`; metal avg `0.0091` n `21`; unknown avg `2.5638` n `1251`
- 1h: commodity avg `-0.0184` n `13`; crypto_alt avg `-1.6696` n `240`; crypto_major avg `-2.1005` n `8`; equity avg `-0.4775` n `169`; fx avg `0.0006` n `6`; index avg `-0.0387` n `27`; metal avg `-0.022` n `21`; unknown avg `8.3821` n `1249`
- 4h: commodity avg `-0.013` n `13`; crypto_alt avg `1.4334` n `240`; crypto_major avg `1.2307` n `8`; equity avg `0.3256` n `169`; fx avg `0.0156` n `6`; index avg `0.0428` n `27`; metal avg `0.0094` n `21`; unknown avg `103.6808` n `1195`
- 24h: commodity avg `-0.2375` n `13`; crypto_alt avg `-9.8619` n `240`; crypto_major avg `-10.6551` n `8`; equity avg `-1.5988` n `169`; fx avg `-0.0098` n `6`; index avg `-0.1162` n `27`; metal avg `-0.099` n `21`; unknown avg `242.3815` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
