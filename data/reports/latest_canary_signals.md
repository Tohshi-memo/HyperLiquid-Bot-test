# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T01:07:35.067389+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1151` n `13`; crypto_alt avg `-0.3161` n `240`; crypto_major avg `-0.2553` n `8`; equity avg `0.0408` n `206`; fx avg `-0.0061` n `6`; index avg `0.0073` n `27`; metal avg `-0.1468` n `21`; unknown avg `0.7458` n `1482`
- 1h: commodity avg `-0.1007` n `13`; crypto_alt avg `-0.1992` n `240`; crypto_major avg `-0.1879` n `8`; equity avg `0.2143` n `206`; fx avg `-0.0114` n `6`; index avg `0.053` n `27`; metal avg `-0.0743` n `21`; unknown avg `0.9872` n `1484`
- 4h: commodity avg `-0.0984` n `13`; crypto_alt avg `0.0374` n `240`; crypto_major avg `-0.0315` n `8`; equity avg `-0.0148` n `206`; fx avg `0.0091` n `6`; index avg `0.0442` n `27`; metal avg `-0.0971` n `21`; unknown avg `-0.4095` n `1396`
- 24h: commodity avg `-0.4232` n `13`; crypto_alt avg `-0.574` n `240`; crypto_major avg `-2.2616` n `8`; equity avg `-1.2316` n `206`; fx avg `-0.1601` n `6`; index avg `-0.0564` n `27`; metal avg `-0.583` n `21`; unknown avg `5.9265` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1629`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1412`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
